# Capacity planning for software architects

Capacity planning translates business demand into infrastructure requirements. The objective is to support peak traffic, data growth and failures while meeting latency, availability and recovery objectives at an acceptable cost. A calculation gives a starting design, not proof that the design meets its SLOs.

## 1. Gather requirements and assumptions

| Input | E-commerce search example |
|---|---:|
| Existing primary indexed data | 600 GB |
| Net daily indexed growth | 5 GB |
| Planning horizon | 365 days |
| Peak search traffic | 10,000 RPS |
| Product updates | 500/sec |
| Mean search latency | 40 ms |
| Search P99 target | Under 100 ms |
| Availability target | 99.99% |
| RPO / RTO | Zero acknowledged updates lost / 5 min |
| Availability zones (AZs) | 3 |
| Target primary shard size | 50 GB |
| Replicas per primary | 2 |
| Disk per data node | 500 GB |
| Target disk occupancy | 70% |
| Participating shards per search | 20 |
| Benchmarked sustainable shard searches per node | 10,000/sec |

RPS means requests per second. An SLO is a service level objective. RPO is the recovery point objective (acceptable data loss). RTO is the recovery time objective (acceptable recovery duration). The shard size, disk occupancy and benchmark are teaching assumptions. The 20 participating shards assume query routing or pruning even though the index has 50 primary shards.

Ask for peak versus average traffic, burst duration, read/write mix, document and response sizes, retention, query complexity, hardware, failure scope and search freshness. Do not infer these from RPS alone.

## 2. Size storage and shards

Projected primary indexed data is existing data plus net growth. Use measured indexed size, not raw JSON size, because compression and index structures change storage requirements.

$$D=600+5\times365=2425\text{ GB}$$

$$P=\lceil2425/50\rceil=49$$

Choose 50 primaries as an illustrative starting point. Average year-end shard size is 48.5 GB. Day-one size is 12 GB. A smaller initial index with later reindexing or splitting may reduce early fan-out. Benchmark both options.

Two replicas mean three copies of every logical shard, not two copies total.

$$S=50(1+2)=150\text{ shard copies}$$

$$D_{rep}=2425(1+2)=7275\text{ GB}$$

At 70% target disk occupancy, a 500 GB disk contributes 350 GB of planned capacity.

$$N_{disk}=\lceil7275/(500\times0.70)\rceil=21$$

With one copy in each AZ, each zone holds 2,425 GB and needs seven nodes. This is disk, not RAM. Fifteen nodes would be 97% full. Reserve space for translogs, segment merges, relocation, skew and growth. Check actual disk watermarks and shard placement. Snapshots require separate storage.

## 3. Convert traffic to concurrency

Little's Law relates average in-flight work to arrival rate and average time in a stable system. Convert milliseconds to seconds first.

$$L=\lambda W=10000\times(40/1000)=400$$

400 requests are in flight on average, not 10,000. Requests arrive and complete continuously. This does not imply 400 threads, connections or CPU cores. Use the mean latency, not P99. If the system is unstable and queues grow indefinitely, the steady-state estimate does not apply.

## 4. Convert user traffic to internal work

```text
10,000 searches/sec
        |
   Coordinator
        |
  20 logical shards per search
        |
200,000 shard searches/sec
```

$$Q=10000\times20=200000\text{ shard searches/sec}$$

A search normally uses one copy of each participating shard, not every replica. A full-index search across 50 shards instead generates 500,000 shard searches/sec. Fetch, retries and coordination add work beyond this simplified query-phase count.

The 500 product updates/sec also generate up to 1,500 logical copy-level indexing operations/sec with two replicas. Bulk requests reduce request overhead, not the number of document updates. Search and indexing costs differ. Do not add their operation counts as if they cost the same. Benchmark the mixed workload.

## 5. Size throughput and failure capacity

The sustainable benchmark is 10,000 shard searches/sec per node under representative conditions.

$$N_{search}=\lceil200000/10000\rceil=20$$

Normal operation needs at least the maximum of storage and search constraints: 21 nodes. With seven nodes per AZ, losing one AZ leaves 14 nodes and 140,000 operations/sec of capacity. Data may survive while throughput fails.

```text
21 nodes:  [7] [7] [7] -> [X] [7] [7] = 14 surviving
30 nodes: [10][10][10] -> [X][10][10] = 20 surviving
39 nodes: [13][13][13] -> [X][13][13] = 26 surviving
```

For equal-sized zones, round the required nodes per zone up before multiplying by the number of zones.

$$N_{AZ}=3\times\lceil20/2\rceil=30$$

Thirty nodes are the theoretical minimum for this workload. The 20 survivors run at 100% of the benchmarked limit. If the target is 80% of that limit:

$$C_{effective}=10000\times0.8=8000$$

$$N_{survive}=\lceil200000/8000\rceil=25$$

$$N_{AZ}=3\times\lceil25/2\rceil=39$$

| Provisioned nodes | Survivors | Normal load / benchmark | Failure load / benchmark |
|---:|---:|---:|---:|
| 21 | 14 | 95.2% | 142.9% |
| 30 | 20 | 66.7% | 100% |
| 39 | 26 | 51.3% | 76.9% |

These percentages are throughput ratios, not CPU utilization. The 80% target is an extra planning assumption. Forced allocation awareness can leave the missing third copy unassigned during an AZ outage. If all three copies must be restored on surviving nodes, recalculate disk capacity and allocation constraints. Three dedicated master-eligible nodes, one per AZ, preserve a two-node voting majority after one AZ fails. Size coordinating nodes and the application tier separately.

## 6. Size CPU, memory and network

Use measured resource demand per operation, not arbitrary hardware ratios. For example, if a shard search consumes 0.2 ms of CPU time on average, 200,000 searches/sec require 40 CPU cores of search work at full utilization. At a 70% CPU target, that becomes approximately 58 cores across surviving nodes. This illustrative estimate excludes indexing, merges, coordination and operating system overhead. A wall-clock latency of 2 ms is not necessarily 2 ms of CPU time.

For memory, measure JVM heap, garbage collection, filesystem cache, query working set and per-request buffers. For example, 400 in-flight requests using 64 KB each consume 25.6 MB of request buffers alone, not total system RAM. Measure per-node shard metadata and cache requirements. Avoid treating disk size as heap size.

For network, multiply request rate by payload size. A 20 KB average response at 10,000 RPS produces 200 MB/sec, or 1.6 Gbit/sec, of response payload alone. Add request traffic, internal shard responses, cross-AZ replication, protocol overhead and recovery traffic. Size each network link separately.

The final data-node count must satisfy every constraint in normal and failure states. Taking the maximum of independently calculated lower bounds is a starting point. Shared resources and placement constraints can require more nodes.

## 7. P99 latency and saturation

P99 is the 99th percentile of measured response times. Sort 10,000 latencies and take the 9,900th value using nearest rank. A 40 ms mean does not determine P99. For example, 98% of requests at 35 ms and 2% at 285 ms have a mean of 40 ms but P99 of 285 ms.

A proposed 100 ms latency budget is 5 ms load balancer, 10 ms application, 10 ms network, 40 ms shard query phase, 10 ms merge, 10 ms fetch, 5 ms serialization and 10 ms buffer. These are engineering budgets, not component P99 values to add together.

Parallel shard search waits for the slowest required response. If each of 20 independent shards meets its 40 ms budget 99% of the time, the probability all meet it is:

$$0.99^{20}=81.79\%$$

To achieve 99% for that phase alone, each shard needs a success probability of approximately 99.9498%. Real latencies can be correlated. Measure end-to-end P99 rather than relying on this model.

Queueing increases near saturation. In a simplified M/M/1 model with arrival rate $\lambda$ and service rate $\mu$, both in requests/sec, mean response time is $1/(\mu-\lambda)$ and P99 is $\ln(100)/(\mu-\lambda)$ seconds. With capacity 1,000/sec, P99 rises from 9.21 ms at 500/sec to 460.52 ms at 990/sec. This model assumes Poisson arrivals, exponential service times and one server. It is not an Elasticsearch prediction.

## 8. Recovery and backlog capacity

At 500 updates/sec, a 30-minute Elasticsearch outage creates 900,000 pending events. PostgreSQL remains the source of truth. Transactional outbox, CDC, durable Kafka retention, version-aware idempotent indexing and safe offset commits support replay. RPO zero also requires durable database replication and safe failover within the agreed failure scope.

$$B=500\times30\times60=900000$$

If the recovered consumer processes 2,000/sec while 500/sec continue arriving:

$$T=B/(2000-500)=600\text{ seconds}$$

To catch up within five minutes after recovery:

$$C=500+900000/300=3500\text{ events/sec}$$

If processing capacity is less than or equal to arrivals, the backlog never drains. Test recovery indexing alongside peak search traffic. Search service recovery, freshness recovery and full replica restoration are different objectives. Restoring 2,425 GB of primary data in 300 seconds alone requires about 8.08 GB/sec aggregate restore throughput, excluding overhead. A warm standby may be needed for a complete-cluster failure RTO.

## 9. Validate the design

Run representative benchmarks with production-like data, mappings, query mix, indexing, hardware and cache states. Use an open-loop load generator where practical to avoid hiding queueing delays. Increase offered traffic until the latency or error SLO fails. Test peak traffic, bursts, one AZ down, shard relocation, cold cache and backlog recovery. Record offered and achieved throughput, P99, error rate, queue depth, CPU, heap, GC, disk latency, network and CDC freshness. Measure recovery time from failure onset to the agreed service restoration condition.

99.99% time-based availability allows 4.32 minutes of downtime in a 30-day month. Multi-AZ deployment does not guarantee this. Define request success and measurement window, including partial results and timeouts. Do not average instance P99 values. Aggregate compatible latency histograms and calculate the percentile from the combined distribution.

## 10. Worked interview answer and formula sheet

| Question | Answer |
|---|---:|
| Average in-flight requests | 400 |
| Shard searches/sec | 200,000 |
| Throughput-only nodes | 20 |
| Storage-only nodes | 21 |
| Equal-AZ minimum after one AZ failure | 30 |
| Equal-AZ count with 80% throughput target | 39 |
| Does this prove P99 under 100 ms? | No |

| Quantity | Formula |
|---|---|
| Projected data | $D_0+g t$ |
| Primary shards | $\lceil D/s\rceil$ |
| Replicated storage | $D(1+r)$ |
| Disk nodes | $\lceil D(1+r)/(d u)\rceil$ |
| Average concurrency | $\lambda W$ |
| Search workload | $\lambda f$ |
| Throughput nodes | $\lceil Q/(c h)\rceil$ |
| Equal-zone resilient nodes | $z\lceil N/(z-k)\rceil$ |
| Backlog | $\lambda t$ |
| Catch-up duration | $B/(c-\lambda)$ |
| Recovery throughput | $\lambda+B/T$ |

Here $g$ is net growth, $t$ is duration in matching units, $s$ is target shard size, $r$ is replica count, $d$ is disk per node, $u$ is disk occupancy target, $f$ is fan-out, $c$ is benchmark capacity, $h$ is throughput target fraction, $z$ is total zones and $k$ is failed zones. In the zone formula, $N$ is the required surviving node count. Combine with the normal storage constraint and any failure-state storage requirement.

Interview approach: clarify NFRs, estimate demand, calculate storage and internal work, benchmark resource capacity, plan for failures, and validate latency and recovery. The numbers above are educational estimates, not measured production capacity.
