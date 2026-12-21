# Reverse Proxy, Load Balancer and API Gateway

Last-minute architecture revision notes. Reading time: 5-8 minutes.

## Core concepts

| Component     | Primary responsibility                         |
|---------------|------------------------------------------------|
| Reverse proxy | Accept requests on behalf of backend servers   |
| Load balancer | Select a backend instance and distribute work  |
| API gateway   | Route APIs and enforce API-level policies      |

These are architectural roles, not necessarily separate components. HAProxy and NGINX can perform multiple roles.

## Reverse proxy

```text
Client -> Reverse Proxy -> Backend Server
```

A reverse proxy hides backend topology, forwards requests and returns responses. It can terminate TLS, filter traffic, cache responses and balance load. Firewalls and network policies must prevent direct backend access. A forward proxy represents clients, whereas a reverse proxy represents servers.

## Load balancer

```text
              Load Balancer
              /     |     \
          Server  Server  Server
             1       2       3
```

| Algorithm            | Behaviour                                  |
|----------------------|--------------------------------------------|
| Round robin          | Sequential selection                       |
| Weighted round robin | Selection proportional to configured weight|
| Least connections    | Prefer fewer active connections            |
| Random               | Random selection                           |
| Consistent hashing   | Stable routing based on a key              |

The objective is appropriate distribution, not necessarily equal distribution. Health checks remove unhealthy backends from selection.

## API gateway

```text
                   API Gateway
              /         |         \
         /orders    /payments    /notify
```

An API gateway is a specialized reverse proxy for API management. Typical responsibilities include authentication, authorization, quotas, rate limiting, version routing, transformations and observability. Business workflows belong in application services or orchestrators.

## Layer 4 vs Layer 7

| Feature                | Layer 4             | Layer 7                 |
|------------------------|---------------------|-------------------------|
| HAProxy mode           | `tcp`               | `http`                  |
| Balancing unit         | TCP connection      | HTTP request            |
| HTTP path/header routing | No                | Yes                     |
| HTTP rate limiting     | No                  | Yes                     |
| TLS passthrough        | Yes                 | No with HTTP inspection |
| HTTP health checks     | Configurable        | Configurable            |
| Typical use            | Redis, DB, raw TCP  | REST, HTTP APIs, gRPC   |
| Processing overhead    | Generally lower     | Generally higher        |

A persistent TCP connection carrying six HTTP requests can send all six to one backend in Layer 4 mode. Layer 7 can distribute individual requests across backends, subject to persistence and routing configuration. Equal connection counts do not guarantee equal request counts.

## HAProxy configuration

One installation can expose TCP and HTTP listeners simultaneously. Example fragments (production timeouts and security configuration omitted):

```haproxy
frontend tcp_frontend
    bind *:5432
    mode tcp
    default_backend database
backend database
    mode tcp
    balance roundrobin
    server db1 10.0.0.1:5432 check
```

```haproxy
frontend api_frontend
    bind *:8080
    mode http
    acl is_payment path_beg /payments
    use_backend payment if is_payment
    default_backend orders
backend payment
    mode http
    balance roundrobin
    server p1 10.0.0.2:8080 check
    server p2 10.0.0.3:8080 check
backend orders
    mode http
    server o1 10.0.0.4:8080 check
```

Database routing requires role-aware selection when replicas have different read/write capabilities. A TCP health check alone does not establish database readiness.

## TLS and mTLS

```text
TLS passthrough:   A ===== HAProxy ===== B
                   |--- one TLS session ---|
TLS re-encryption: A ===== HAProxy ===== B
                   TLS 1           TLS 2
```

Passthrough preserves direct client-to-backend TLS authentication but prevents HTTP inspection. Termination and re-encryption allow HTTP inspection and encrypt both network segments using separate TLS sessions. With downstream mTLS, the backend authenticates HAProxy, not the original caller. Trusted identity headers or signed tokens can propagate identity but do not replace direct original-client certificate authentication. Strip spoofable identity headers and validate token signatures, issuer, audience and expiry.

## North-south and east-west traffic

North-south traffic crosses a system boundary. East-west traffic flows between internal services. API gateways commonly manage ingress, while internal load balancers and service meshes manage service-to-service traffic.

## High availability

| Mechanism             | Behaviour                              |
|-----------------------|----------------------------------------|
| Client-side failover  | Client selects another endpoint        |
| Keepalived / VRRP     | Virtual IP moves to a healthy node     |
| DNS failover          | DNS returns healthy endpoints          |
| Managed LB / ECMP     | Infrastructure distributes traffic     |

Active-passive uses a primary and standby. Active-active uses multiple serving instances. Keepalived can track the HAProxy process as well as node availability. VIP movement requires network support. Existing TCP connections and in-flight requests generally do not migrate during failover.

## N+1 redundancy and capacity headroom

Assume 8,000 RPS peak traffic and 5,000 RPS capacity per instance.

$$
N=\left\lceil\frac{8000}{5000}\right\rceil=2
$$

Deploy three instances to tolerate one instance failure.

| Scenario                  | 2 instances | 3 instances |
|---------------------------|-------------|-------------|
| Normal utilization        | 80%         | 53.3%       |
| Capacity after failure    | 5,000 RPS   | 10,000 RPS  |
| Demand after failure      | 160%        | 80%         |

$$
\text{Required instances}=\left\lceil\frac{\text{Peak RPS}}{\text{Capacity per instance}\cdot\text{Target utilization}}\right\rceil+\text{Tolerated failures}
$$

This assumes identical instances and even distribution. Benchmark capacity against latency objectives. Distribute instances across independent failure domains such as hosts, racks and availability zones. N+1 instance redundancy does not automatically imply availability zone resilience.

## Health checks and overload protection

| Mechanism          | Responsibility                         |
|--------------------|----------------------------------------|
| TCP health check   | Verify connection acceptance           |
| HTTP health check  | Verify application response            |
| Readiness check    | Verify ability to serve traffic        |
| Rate limiter       | Restrict request rate                  |
| Bulkhead           | Limit concurrent work                  |
| Circuit breaker    | Protect against failing dependencies   |
| Timeout            | Limit waiting time                     |
| Backpressure       | Control work accumulation              |
| Load shedding      | Reject excess work                     |
| Idempotency        | Prevent duplicate side effects         |
| Connection pooling | Reduce connection setup overhead       |

A timeout does not prove an operation failed. A payment may have committed before its response was lost. Retrying requires application-level idempotency. Scaling upstream services without accounting for downstream capacity can cause cascading failures.

## Final revision

- Reverse proxy represents servers. Load balancer selects instances. API gateway manages APIs and policies.
- Layer 4 balances connections. Layer 7 can balance HTTP requests.
- TLS passthrough preserves original TLS identity. TLS termination creates a new trust boundary.
- Redundancy alone is not high availability. Surviving capacity and failure isolation matter.
- Load balancing distributes work. Overload protection controls work.
