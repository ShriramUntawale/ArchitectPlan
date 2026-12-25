# Elasticsearch: architecture revision guide

Elasticsearch is a distributed search and analytics engine built on Apache Lucene. It supports full-text search, exact matching, numeric ranges, aggregations and relevance ranking. A transactional bookstore can keep PostgreSQL as its source of truth and use Elasticsearch as a rebuildable search projection.

## Documents, mappings and data modelling

An index is a logical collection of JSON documents. A mapping defines field types and how fields are indexed and exposed for search, sorting and aggregation. Dynamic mapping infers types from incoming data. Explicit mappings are safer in production because unexpected fields and incorrect inferred types can cause mapping conflicts or mapping explosion. Index settings control primary shards, replicas and refresh behavior.

```json
PUT /books
{
  "settings": {"number_of_shards": 3, "number_of_replicas": 1},
  "mappings": {"properties": {
    "title": {"type": "text", "fields": {"keyword": {"type": "keyword"}}},
    "author": {"type": "keyword"},
    "price": {"type": "double"},
    "published_date": {"type": "date"}
  }}
}
```

Use `title` for full-text search and `title.keyword` for exact matching or alphabetical sorting. Use `author` for exact matching, with a normalizer if case-insensitive matching is required. For actual monetary calculations, consider integer minor units or `scaled_float` rather than floating-point prices.

Embed reviews when they are small, bounded and usually retrieved with the book. Ordinary object arrays flatten fields, which can produce false cross-object matches. Use `nested` when conditions must match the same review, but remember that nested updates reindex the parent block. Separate reviews into their own index when they grow independently or change frequently. Elasticsearch does not offer general relational joins across indices. Parent-child relationships within an index require routing and add query overhead.

## Cluster, nodes and Lucene hierarchy

![Cluster and storage hierarchy](hierarchy.svg)

A cluster can contain one or more nodes. An Elasticsearch index has primary shards and optional replica copies. Each shard copy is an independent Lucene index containing immutable segments. Segments hold searchable structures and stored fields.

| Role | Responsibility |
| --- | --- |
| Master-eligible | Participates in elections and cluster-state publication |
| Elected master | Manages metadata, membership and shard allocation, not individual searches |
| Data | Stores shards, indexes documents and executes searches and aggregations |
| Ingest | Runs optional document transformation pipelines |
| Coordinating | Routes requests and merges responses; every node can coordinate |

Data nodes need CPU, heap, filesystem cache, disk throughput and network capacity. Dedicated roles can isolate workloads in larger deployments. Three master-eligible nodes across failure domains are a common starting point for quorum-based availability.

## Indexing, updates and durability

![Indexing and replication](write.svg)

The receiving node routes a document to its primary shard using a hash of the routing value (normally the document ID). An optional ingest pipeline transforms the document first. The primary validates and executes the operation, then forwards it to in-sync replicas. Acknowledgement follows successful replication or removal of failed copies from the in-sync set. `wait_for_active_shards` is a precondition, not a guarantee that every configured replica remains available throughout the write.

Lucene segments are immutable. An update indexes a new document version and marks the old version deleted. A delete marks the old version deleted without creating a replacement user document. An upsert inserts if absent or updates if present. Background merges reclaim eligible deleted records, subject to retention requirements. Frequent updates cause write amplification and merge pressure. Append-heavy logging workloads can still be a good fit for Elasticsearch.

| Mechanism | Purpose |
| --- | --- |
| Refresh | Opens new searchable segments; normally around one second for actively searched indices in standard deployments |
| Translog | Recovers operations not yet included in a Lucene commit |
| Flush | Performs a Lucene commit and starts a new translog generation |
| Merge | Combines segments and reclaims eligible deleted records |

A successful write does not imply immediate search visibility. Real-time GET by ID can see changes before search does. With default request translog durability, acknowledged writes are fsynced on the primary and allocated replicas involved in the write. `refresh=wait_for` waits for visibility without forcing a refresh on every write. Replication is not a substitute for snapshots.

## Analyzers and inverted indexes

An analyzer applies optional character filters, exactly one tokenizer and optional token filters. Analysis happens at index time and for analyzed queries at search time. Compatible analyzers are normally used at both stages.

| Analyzer | Tokens for `The books are great.` |
| --- | --- |
| Standard | the, books, are, great |
| English | book, great |
| Whitespace | The, books, are, great. |
| Keyword analyzer | The books are great. (one token) |

The inverted index maps terms to posting lists of matching documents. Depending on configuration, postings also contain frequencies, positions and offsets. Keyword fields also use inverted indexes, normally with one term per value.

| Document | Title |
| --- | --- |
| 1 | Java programming |
| 2 | Advanced Java |
| 3 | Python programming |
| 4 | Java concurrent programming |

| Term | Posting list |
| --- | --- |
| java | 1, 2, 4 |
| programming | 1, 3, 4 |
| advanced | 2 |
| python | 3 |
| concurrent | 4 |

A default `match` query for Java programming uses OR and matches documents 1, 2, 3 and 4. With AND it matches 1 and 4. `match_phrase` requires the analyzed terms in sequence by default and matches 1. A `term` query does not analyze its input and is appropriate for exact keyword values.

## Doc values, numeric indexes and source

![Search data structures](structures.svg)

| Structure | Access pattern |
| --- | --- |
| Inverted index | Term to matching document IDs |
| BKD tree | Numeric, date and spatial range matching |
| Doc values | Document to field value for sorting, aggregations and scripts |
| `_source` | Retrieve the original JSON by default |

Doc values are compressed column-oriented structures per segment, not a single global array. They are normally enabled for keyword, numeric and date fields, not text. Numeric range queries generally use indexed points (BKD), though Lucene can choose doc-values-based execution in some contexts. PostgreSQL can also sort efficiently using a B-tree and may perform index-only scans. Row storage does not imply fetching every full row.

## Distributed search and relevance

![Distributed query and fetch phases](search.svg)

The coordinator identifies relevant shards and selects one available copy of each. Each shard analyzes the query, finds matching documents and collects local top hits. The coordinator merges candidate references and sort values, then fetches the winning documents from their shards. It does not fetch all matching JSON documents. Lucene can reorder or optimize operations internally.

```json
GET /books/_search
{
  "size": 10,
  "query": {"bool": {
    "must": [{"match": {"title": {"query": "Java programming", "operator": "and"}}}],
    "filter": [
      {"term": {"author": "Robert Martin"}},
      {"range": {"price": {"gte": 300, "lte": 1000}}}
    ]
  }},
  "sort": [{"price": "asc"}]
}
```

Title and author use inverted indexes. Price range generally uses BKD. Price sorting uses doc values. With three shards, at most 30 local top-10 candidates are merged before fetching the global top 10. The default hit size is 10. Explicit field sorting normally skips scoring unless requested or required. Query context can score relevance, while filter context tests eligibility without scoring and eligible filters may be cached. The title could also be a filter here.

BM25 is the default relevance similarity. It rewards matching terms, gives rarer terms more weight, saturates the benefit of repeated terms and normalizes for field length. Default distributed scoring uses shard-local statistics, which can differ across shards. `dfs_query_then_fetch` can gather global term statistics at extra cost. BM25 scores are not probabilities.

Deep pagination is expensive. With 20 shards and `from: 100000, size: 10`, each shard may collect up to 100,010 candidates, or 2,000,200 across shards, before the coordinator discards the first 100,000 global hits. The default result window is 10,000. Prefer `search_after` with a deterministic sort and point-in-time (PIT) for deep sequential pagination. PIT preserves a search view but consumes resources and should be closed. It does not provide arbitrary page jumps.

## Sharding: six architect interview questions

### How many primary shards should I create?

Estimate retained primary indexed size from representative ingestion, not raw JSON alone. A common starting guideline is 10-50 GB per shard and fewer than 200 million documents per shard, not a hard limit. For 300 GB and a 30 GB target, start with 10 primaries. With one replica, 20 copies occupy roughly 600 GB before merge headroom, translogs and other overhead. On three evenly loaded data nodes this averages 200 GB per node. Benchmark peak indexing throughput, query fan-out, p95/p99 latency, recovery time, skew and failure capacity. Choose replicas separately for availability and read concurrency. Avoid choosing shard count solely from node count.

### What happens when a data node crashes?

![Shard failure and recovery](failure.svg)

The elected master detects loss of membership and updates allocation. If an in-sync replica exists for a lost primary, it can be promoted. Searches route to surviving copies, although in-flight requests can fail or return partial results depending on settings. Missing replicas are rebuilt on eligible nodes when capacity and allocation rules allow. Green means all copies assigned, yellow means all primaries assigned but some replicas missing, red means at least one primary unassigned. Red does not mean every index is unavailable. Without a surviving in-sync copy, affected data may require recovery from the original node or a snapshot. Never force allocation of a stale primary without accepting possible data loss.

### How is a replica promoted to primary?

The master selects an eligible in-sync replica and publishes the new cluster state. The primary term increases, fencing obsolete primary operations. Sequence numbers and checkpoints help recovery identify missing operations. The promoted copy handles new writes and replication. A returning old primary must recover as an appropriate shard copy rather than continue independently. Master quorum and in-sync allocation protect against unsafe promotion, but do not guarantee zero loss under every failure scenario.

### What happens when I add a new data node?

The node joins the cluster and becomes eligible for allocation. Elasticsearch may relocate existing shard copies to balance disk usage and workload, subject to tier, awareness, disk watermarks and other rules. The source remains available during relocation until the target is ready. Recovery consumes network, disk and CPU. Adding nodes does not automatically split existing primary shards. More nodes than usable shard copies may provide little benefit for that index.

### Can I increase the number of primary shards?

Not directly on an existing index. Use the split API to create a new index with a compatible multiple of the original primary count, subject to routing-shard constraints and prerequisites such as a read-only source and green health. Alternatively reindex into a new index with the desired shard count. Use aliases for an atomic cutover, and handle concurrent writes using a pause or a reliable replay/CDC strategy. Rollover can set a different shard count for future indices. Replica count can be changed dynamically.

### Why can too many shards degrade performance?

Every shard is a Lucene index with segments, metadata, file handles, caches and recovery work. More shards increase cluster-state and coordination overhead, search fan-out, candidate merging and contention for CPU and search threads. Small shards may waste resources, while very large shards can slow recovery and limit parallelism. Benchmark the balance rather than maximizing shard count.

## CDC and production architecture

![CDC synchronization architecture](cdc.svg)

A blog or book service writes PostgreSQL. Debezium captures committed changes from the WAL, Kafka retains events, and an indexing consumer applies them to Elasticsearch. Search requests use Elasticsearch while transactional reads can use PostgreSQL. This avoids an unsafe dual write to two independent systems. Search freshness includes CDC lag, consumer lag and refresh delay.

| Failure or change | Design response |
| --- | --- |
| Elasticsearch unavailable | Retain events, retry with backoff, monitor lag and apply backpressure |
| Duplicate events | Stable document IDs and idempotent operations |
| Out-of-order events | Per-key ordering and monotonic source versions, including deletes |
| Poison event | Durable dead-letter handling, alert and replay |
| Index corruption | Rebuild from consistent snapshot plus subsequent changes |
| Mapping change | Versioned index, reindex/replay and atomic alias switch |
| Stale search after publish | Define freshness SLO and offer authoritative read by ID |

Stable IDs alone do not prevent stale events from overwriting newer data. Ensure delete handling cannot resurrect records through delayed events. Monitor CDC retention and lag, indexing rejections, disk watermarks, heap, merge pressure, shard health and search tail latency. Use bulk indexing with bounded batches and concurrency. Snapshots protect against failures that replicas cannot cover. Elasticsearch can be a primary store for appropriate search-centric or logging workloads, but transactional invariants often favor a relational source of truth.

## Worked architecture exercise: e-commerce product search

The system starts with 600 GB of indexed primary data, grows by 5 GB per day, serves 10,000 search requests/sec and receives 500 product updates/sec. The targets are P99 below 100 ms, 99.99% availability, zero acknowledged product updates lost (RPO), and recovery within five minutes (RTO). PostgreSQL is the source of truth. Kafka and CDC synchronize Elasticsearch across three availability zones (AZs).

### Storage and shard sizing

| Calculation | Result |
| --- | --- |
| Annual growth | 1,825 GB |
| Projected primary data | 2,425 GB |
| Primary shards at 50 GB target | 49 minimum, round to 50 |
| Two replicas per primary | 150 total shard copies |
| Replicated indexed data | 7,275 GB |
| 15 nodes with 500 GB disks | 97% utilization, insufficient headroom |
| Capacity at 70% target utilization | 10,393 GB |
| Balanced storage-based node count | 21 nodes, seven per AZ |

The storage estimate is disk capacity, not RAM. Reserve space for merges, translogs, recovery and growth. The 70% target is an illustrative engineering choice. CPU, RAM, disk I/O and measured throughput may require more nodes. The 50 GB shard size is a guideline, not a limit.

### AZ failure, availability and RTO

Deploy three dedicated master-eligible nodes, one per AZ, and use allocation awareness to place one copy of each shard in each zone. Forced awareness can leave missing copies unassigned during a zone outage instead of overloading surviving zones. With one AZ down, two master voters retain quorum, eligible in-sync replicas replace lost primaries, and 100 shard copies on 14 data nodes remain. After promotion the cluster is yellow until replicas are restored. Surviving nodes face 1.5 times their normal load, assuming even distribution.

![Three-zone deployment and failure](az-capacity.svg)

Multi-AZ improves availability but does not guarantee 99.99%. A 30-day time-based availability budget is 4.32 minutes. A single five-minute complete outage exceeds it. Define the request-based SLI as successful eligible searches divided by total eligible searches. Agree on whether partial results, stale data and timeouts count as failures.

RTO is the maximum acceptable time to restore a defined service. Search availability, indexing availability, search freshness and full replica recovery are different milestones. For an AZ failure, an illustrative budget is 30 seconds for detection, 15 for election, 30 for promotion/routing and 45 for client recovery and validation: 120 seconds total. Measure this with failure injection rather than assuming these times.

A complete cluster loss is different. Restoring 2,425 GB at an effective aggregate primary restore rate of 1 GB/sec takes about 40.4 minutes, before provisioning and replica recovery. A five-minute restore would need at least 8.08 GB/sec before overhead. If the RTO covers this failure, consider a warm standby or cross-cluster replication, and test failover. Replicas are not backups.

### RPO and a 30-minute Elasticsearch outage

Write the product change and outbox event in the same PostgreSQL transaction. Use synchronous database replication and safe failover within the agreed failure scope, durable CDC offsets and WAL retention, replicated Kafka with `acks=all` and suitable minimum ISR, and consumer offset commits only after successful indexing. Inspect individual bulk response failures. Use stable document IDs plus monotonic source versions, including deletion handling, to prevent stale retries from overwriting or resurrecting products. Keep failed events durably for replay and reconcile against PostgreSQL. A transactional outbox alone does not guarantee RPO zero.

At 500 updates/sec, a 30-minute outage accumulates 900,000 events. If recovery throughput is 2,000 events/sec while new events arrive at 500/sec, net clearance is 1,500/sec and catch-up takes 600 seconds (10 minutes). To catch up in five minutes after service recovery, provision at least 3,500 events/sec. Test this extra indexing load alongside search traffic. If processing capacity does not exceed arrival rate, the backlog never drains.

Search freshness is separate from RPO. For example, agree with the business whether 99.9% of committed updates must become searchable within five seconds. A 30-minute search outage cannot itself satisfy a five-minute search RTO without an alternative serving path.

### Search fan-out and growth strategy

A full-index search touches one copy of each of 50 logical shards, not all 150 copies. At 10,000 RPS this generates 500,000 shard query operations/sec, excluding fetch and retries. With 21 nodes the average is 23,810 operations/sec/node. With 14 surviving nodes it is 35,714. Each logical shard receives 10,000 operations/sec across its copies, or about 3,333 per copy normally and 5,000 after an AZ loss. Dividing incoming RPS by data nodes does not calculate shard workload.

| Growth option | Trade-off |
| --- | --- |
| 50 primaries upfront | 12 GB per shard initially, 48.5 GB after one year. Avoids migration but incurs full fan-out immediately. |
| Start with 15 primaries | 40 GB initially. Split into a supported multiple or reindex before shards grow too large. Requires migration capacity and planning. |
| Category indices | Category searches can target fewer shards. Global searches still fan out. Uneven category sizes and cross-category products complicate management. |
| Custom routing | Route category-specific searches to fewer shards when routing is known. Risks hot shards and skew. Global searches still fan out. |

For a mutable product catalog, start with a benchmarked shard count and use versioned indices plus aliases for planned migration. Consider category partitioning only if query patterns and category sizes justify it. Time-based rollover is more natural for append-heavy data than mutable products. Synchronize concurrent writes and deletes before an atomic alias switch.

## Calculating P99 and performance capacity

P99 is the latency at or below which 99% of observed requests complete. Sort N measured latencies and select rank $\lceil 0.99N\rceil$ using the nearest-rank method. For 10,000 samples, use the 9,900th value. At 10,000 RPS over a minute, at least 594,000 of 600,000 requests must complete below 100 ms to meet a strict P99 below 100 ms. Measure at the agreed end-to-end boundary and define how errors and timeouts are counted.

### Allocate the latency budget

| Component | Illustrative budget |
| --- | --- |
| Load balancer | 5 ms |
| Search service | 10 ms |
| Network | 10 ms |
| Distributed query phase | 40 ms |
| Global merge | 10 ms |
| Fetch | 10 ms |
| Serialization | 5 ms |
| Contingency | 10 ms |
| Total | 100 ms |

These are design budgets, not measured percentiles. Do not add component P99 values to obtain end-to-end P99. PostgreSQL, Kafka and CDC are outside the synchronous search path. Indexing can still compete for resources.

Sequential calls add their actual durations. Parallel shard queries wait for the slowest required response, assuming they execute concurrently. Queueing and concurrency limits can introduce additional waves of work.

$$
T_{search} \approx T_{overhead} + \max(T_1,\ldots,T_n)
$$

If each of 50 independent shard queries meets a 40 ms budget with probability 0.99, the probability that all meet it is $0.99^{50}=60.5\%$. To achieve 99% for the query phase alone, each shard needs probability $0.99^{1/50}=99.9799\%$. This assumes independent, identically distributed shard latencies. Shared resources can correlate them. It does not establish end-to-end P99.

![Tail latency and fan-out](tail-latency.svg)

### Little's Law and queueing

Little's Law uses averages in a stable system: $L=\lambda W$. At 10,000 RPS and 50 ms average response time, 500 requests are in flight on average. At 500,000 shard operations/sec and 2 ms average shard operation time, 1,000 shard operations are in flight. Neither number directly determines CPU cores or P99.

In an illustrative M/M/1 queue with capacity 1,000 operations/sec, Poisson arrivals and exponential service times, mean response time is $1/(\mu-\lambda)$ seconds and P99 is $\ln(100)/(\mu-\lambda)$ seconds. At 70% utilization P99 is 15.35 ms. At 95% it is 92.10 ms. At 99% it is 460.52 ms. Elasticsearch is not an M/M/1 queue. The model demonstrates why saturation increases tail latency.

### Benchmark-driven node sizing

Suppose a representative benchmark suggests a sustainable 15,000 shard operations/sec per node. At 500,000 operations/sec we need 34 surviving nodes. With three equal AZs, provision 51 nodes (17 per AZ) to retain 34 after losing one. This exceeds the 21-node storage minimum. It is a hypothetical throughput estimate, not proof of P99 compliance. Test representative queries, indexing, peak traffic, AZ failure, recovery and backlog replay at cluster level. Use open-loop load generation where practical to avoid hiding queueing delays.

### Latest exercise: worked answer

Given 10,000 search RPS, 40 ms average latency, 20 shards per search, sustainable throughput of 10,000 shard operations/sec/node, three AZs and a 21-node storage minimum:

| Question | Answer |
| --- | --- |
| Average concurrent searches | 400, using $10000\times0.040$ |
| Shard operations per second | 200,000, using $10000\times20$ |
| Throughput-only surviving nodes | 20, using $\lceil200000/10000\rceil$ |
| Provisioned nodes for one AZ failure | 30, ten per AZ, leaving 20 survivors |
| Does this guarantee P99 below 100 ms? | No. Measure end-to-end P99 under representative peak and failure workloads. |

The final starting estimate is 30 nodes because it exceeds the storage minimum of 21. Normal load is about 6,667 shard operations/sec/node and failure load is 10,000. This assumes balanced placement, no additional recovery overhead and a sustainable benchmark limit. If the requirement is to restore all replicas during the outage, recalculate disk headroom separately.

### Monitoring and validation

Track end-to-end P50/P95/P99, success rate, timeouts, search queues and rejections, CPU, JVM heap and GC, filesystem cache, disk I/O and watermarks, unassigned shards, recovery duration, segment merges, Kafka lag, CDC lag, outbox backlog, DLQ and end-to-end search freshness. Use Micrometer histograms with appropriate buckets and aggregate bucket counts across instances before calculating P99. Never average instance-level percentiles.

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(http_server_requests_seconds_bucket{
      uri="/products/search"
    }[5m])
  )
)
```

This estimates P99 over a rolling five-minute window. A suitable 100 ms bucket can measure the fraction meeting a non-strict 100 ms threshold directly. Define the measurement boundary, error handling and window with the business.

## Revision checkpoints

- Explain why text and keyword both use inverted indexes.
- Distinguish numeric range matching from sorting and document retrieval.
- Explain why acknowledgement, durability and search visibility differ.
- Explain why adding nodes does not increase primary shard count.
- Explain why replicas improve availability but do not replace backups.
- Explain why deep pagination is expensive and why CDC needs version handling.

## Further reading

- [Elasticsearch documentation](https://www.elastic.co/docs)
- [Size your shards](https://www.elastic.co/guide/en/elasticsearch/reference/current/size-your-shards.html)
- [Reading and writing documents](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-replication.html)
- [Paginate search results](https://www.elastic.co/guide/en/elasticsearch/reference/current/paginate-search-results.html)

The sizing examples are illustrative starting points, not measured production recommendations. The guide assumes a conventional self-managed Elasticsearch deployment. Managed and serverless defaults can differ.
