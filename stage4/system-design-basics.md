# Stage 4 — System Design for DevOps Engineers

**Module:** stage4/system-design-basics.md  
**Goal:** Apply system design thinking to DevOps/cloud infrastructure problems — logging, CI/CD, metrics, feature flags, deployment systems.

---

## How DevOps System Design Is Different

Traditional system design (think: design Twitter/Instagram) is about scaling consumer apps. DevOps system design is about building the **infrastructure that enables those apps** — and you're asked to design things like:

- A log aggregation pipeline
- A CI/CD system
- A distributed cron job scheduler
- A metrics collection system
- A secrets management service
- A feature flag system

The **framework is the same** — clarify scope, design high-level, deep dive on bottlenecks, trade-offs. But the **domain vocabulary and trade-offs are different**.

---

## The 4-Step Framework (Again, Applied to DevOps)

```
Step 1: Clarify scope — what are we building, for how many users/services?
Step 2: High-level design — components and connections
Step 3: Deep dive — where are the bottlenecks? What breaks at scale?
Step 4: Trade-offs — what would you change if you had more time/money?
```

---

## Example 1: Design a Log Aggregation System

**Ask first:** "How many logs per second? How many services? What do we need to query? How long to retain?"

**Scope:** 1000 services, 100K logs/sec, query by time + service name + log level, 30-day retention.

### High-Level Design

```
Services → Filebeat/Fluentd (agent) → Kafka (ingestion buffer) → Logstash/Consumer → Elasticsearch
                                                                                       ↓
                                                                              Kibana (UI queries)
```

**Key components:**
- **Ingestion:** Kafka handles burst traffic (100K logs/sec), absorbs backpressure from consumers
- **Storage:** Elasticsearch, sharded by service name. Time-based indices (`logs-2026-06-04`). Retention policy deletes old indices.
- **Query:** Kibana for humans, direct ES API for automation

### Bottlenecks and Solutions

| Bottleneck | Solution |
|-----------|---------|
| Kafka single point of failure | Multi-broker Kafka cluster, replication factor 3 |
| ES query too slow for large time ranges | Pre-aggregate at ingestion time (e.g., count by level per minute) |
| ES disk running out | Retention policy + ILM (Index Lifecycle Management) — hot → warm → cold → delete |
| Agents on every service too heavy | Lightweight agent (Filebeat), sidecar pattern in K8s |
| Too much data ingestion | Sampling — drop DEBUG logs under normal load, keep ERRORs always |

### Trade-offs

- **Kafka vs SQS:** Kafka has better ordering guarantees + replay. SQS is simpler. If you need replay (rewind to a point in time), Kafka wins.
- **Elasticsearch vs ClickHouse:** ClickHouse is faster for analytics queries (OLAP). ES is better for full-text search on log content. Which matters more to you?
- **Real-time vs batch:** Real-time (streaming) is more complex. Is sub-second latency needed, or is 1-minute delay acceptable?

---

## Example 2: Design a CI/CD Pipeline System

**Ask first:** "How many builds per day? How long can a pipeline take? Do you need parallel jobs? Artifacts?"

**Scope:** 500 builds/day, max 30 min for a pipeline, parallel test execution, artifact storage.

### High-Level Design

```
Git push → Webhook → API Server → Redis Queue → Workers (parallel)
                                     ↓
                              Artifact Store (S3/GCS)
                                     ↓
                              Deploy to: Staging → Manual Approval → Prod
```

**Key components:**
- **API Server:** Receives webhook, writes job to Redis queue, tracks state in DB
- **Job Queue:** Redis with multiple workers. Each worker picks a job, runs it, reports back
- **Workers:** Ephemeral (spin up on demand in K8s or EC2). Each run gets a fresh VM/container
- **Artifact Store:** S3 for build artifacts (compiled binaries, Docker images)
- **State DB:** Postgres — job state, build history, who triggered, git SHA

### Bottlenecks and Solutions

| Bottleneck | Solution |
|-----------|---------|
| Single worker can't keep up | Horizontal scaling — add more workers, auto-scale based on queue depth |
| Slow artifact upload | Stream artifacts directly to S3, don't go through API server |
| Shared test state | Isolate each test run in Docker container, tear down after |
| Conflicting deploys | Lock on the target environment (staging or prod) — only one pipeline deploys at a time |
| Long pipeline (30+ min) | Break into stages, run independent stages in parallel |

### Pipeline Stage Design

```
[Build] → [Unit Tests] → [Integration Tests]
     ↓           ↓
  Docker push   Deploy to Dev
                    ↓
              Deploy to Staging (manual approval)
                    ↓
              Deploy to Prod (canary: 5% → 50% → 100%)
```

**Canary vs Blue-Green vs Rolling:**
- **Canary:** 5% of traffic to new version, monitor error rate, gradually increase
- **Blue-Green:** Two identical environments, switch all traffic at once
- **Rolling:** Gradually replace old pods with new ones (Kubernetes default)

---

## Example 3: Design a Distributed Cron Job System

**Ask first:** "How many jobs? How often? Can jobs be skipped if busy? Do you need exactly-once?"

**Scope:** 1000 cron jobs, some run every minute, some once a day. Jobs must not overlap. If a machine fails, another picks up the job.

### High-Level Design

```
Cron Scheduler (leader) + Multiple Workers

Leader election (Zookeeper or etcd):
- One leader at a time
- If leader dies, another worker becomes leader
- Leaders schedule jobs into a Redis sorted set (score = next_run_time)

Workers:
- Pop jobs from Redis sorted set when their time has come
- Lock the job (Redis SETNX with TTL) so other workers don't run it
- Execute the job
- Update last run time
- Re-add to sorted set with next_run_time
```

**Key insight:** Use Redis for both scheduling (sorted set by time) and locking (SETNX).

### Exactly-Once Job Execution

```
Problem: Worker starts job, dies mid-execution. No one knows if it finished.

Solution: Job has 3 states: SCHEDULED → RUNNING → COMPLETED
- Worker claims job: SETNX with TTL (e.g., 5 min). If won, set state=RUNNING.
- Before TTL expires, worker must either complete or extend the lock.
- If TTL expires, another worker sees RUNNING state with stale lock, picks it up.
```

**Idempotency:** Jobs themselves should be idempotent. If you run them twice, nothing bad happens.

### Trade-offs

- **Leader election (Zookeeper vs etcd vs consul):** Zookeeper is proven but heavy. etcd is lighter and built into K8s. Consul has better service discovery.
- **Persistence:** If Redis dies, you lose pending jobs. Use Redis Cluster + AOF persistence, or use Postgres as backup store.
- **Monitoring:** Jobs that fail silently are the worst. Always have alerting on missed runs.

---

## Example 4: Design a Metrics Collection System

**Ask first:** "Pull or push? How many metrics? What resolution? What query patterns?"

**Scope:** 1000 services, 1M metrics, 10-second resolution, need to query by service and time range.

### Pull Model (Prometheus Style)

```
Prometheus Server
    ↓ pull (every 10s)
Service:9090/metrics  (exposes /metrics endpoint)
Service:9091/metrics
Service:9092/metrics
```

- Prometheus scrapes each service at a fixed interval
- Each service exposes a `/metrics` endpoint with internal metrics (CPU, memory, request count, latency)
- Prometheus stores time series in local TSDB (no central server needed)
- Query: PromQL

**Problems at scale:** Prometheus is designed for single-node. Federation (one Prometheus per team, roll up to central) is the typical scaling approach.

### Push Model (DataDog / StatsD Style)

```
Service → StatsD client → Aggregator (UDP) → Central Server → Time-series DB
```

- Services push metrics to an aggregator
- Aggregator batches and forwards to central server
- Better for high-cardinality services (many unique metrics per service)

### Storage: Hot/Cold

```
Hot storage: Last 24 hours (fast SSD, in-memory caching)
Cold storage: Older data (S3, cheaper, queryable via Athena or Parquet)
```

Query patterns:
- "Show me CPU for service X over the last hour" → hot storage (fast)
- "Show me p99 latency for service X over the last 30 days" → cold storage (slower)

---

## Example 5: Design a Feature Flag System

**Ask first:** "How many flags? How often evaluate? What targeting rules?"

**Scope:** 10,000 feature flags, need to evaluate in < 5ms per request, support percentage rollouts + user segment targeting.

### High-Level Design

```
SDK (embedded in service) → Feature Flag Service (in-process cache)
                               ↓
                        Redis (source of truth)
                               ↓
                        Flag management UI (API + Dashboard)
```

**Key components:**
- **SDK:** Embedded in your application. Caches flag values locally. Refreshes every N seconds or on config change.
- **Flag Service:** Holds the current flag configuration. Reads from Redis cache.
- **Redis:** Stores flag configurations as JSON
- **Management UI:** Create/edit flags, set targeting rules, see audit log

### Flag Evaluation

```python
def evaluate_flag(flag: dict, user_id: str, user_attrs: dict) -> bool:
    """
    flag = {
        "name": "new_pricing",
        "enabled": True,
        "rules": [
            {"type": "percentage", "value": 20},  # 20% of users
            {"type": "user_segment", "value": "beta_users", "attr": "plan"}
        ]
    }
    """
    if not flag["enabled"]:
        return False

    for rule in flag["rules"]:
        if rule["type"] == "percentage":
            # Deterministic: same user always gets same result
            if hash(user_id + flag["name"]) % 100 < rule["value"]:
                return True
        elif rule["type"] == "user_segment":
            if user_attrs.get(rule["attr"]) == rule["value"]:
                return True

    return False
```

**Percentage rollout:** Hash `user_id + flag_name` → deterministic mod 100. User always sees the same result. Change the hash function? No — that would make old users see a different value.

### Trade-offs

- **Evaluation latency:** In-process cache (<1ms) vs remote call (10-50ms). Go with in-process.
- **Consistency:** If you update a flag, how long until all services see it? Redis pub/sub pushes updates immediately.
- **Audit log:** Who changed a flag and when? Store in append-only log (e.g., Postgres).

---

## Common DevOps System Design Topics

### Sharding Strategies

| Strategy | When to Use | Example |
|----------|-------------|---------|
| **Shard by entity** | Data naturally partitions | Shard logs by service name |
| **Shard by time** | Time-series data | Shard metrics by day/week |
| **Shard by hash** | Even distribution | Hash by user_id for user data |

### Caching Patterns

| Pattern | Description | Use Case |
|---------|-------------|---------|
| **Cache-aside** | Check cache, miss → DB → write to cache | General read-heavy data |
| **Read-through** | Cache fetches from DB automatically | Transparent caching |
| **Write-through** | Write goes to cache and DB simultaneously | Consistent reads |
| **Write-behind** | Write to cache, async flush to DB | High write throughput |

### Rate Limiting

| Algorithm | Description | Trade-off |
|-----------|-------------|-----------|
| **Token bucket** | Tokens refilled at rate r, each request consumes a token | Allows bursts |
| **Leaky bucket** | Fixed output rate, queue overflows if input exceeds | Smooth output |
| **Fixed window** | Count requests in fixed time window | Simple but has boundary issues |
| **Sliding window** | Rolling time window, smoother | More accurate |
| **Sliding log** | Store timestamp of each request | Most accurate but high memory |

### Consistency Models (CAP Theorem)

For DevOps systems (logging, metrics, CI/CD), you usually choose **AP with eventual consistency**:

- **Availability:** The system always responds, even if some nodes are down
- **Partition tolerance:** Network partitions happen (datacenter goes offline)
- **Eventual consistency:** Data might be temporarily out of sync, but eventually converges

**Example:** If Kafka broker goes down, you lose some logs. You accept this because:
- System stays available
- Next day you investigate missing logs and fix the broker
- You add replication factor = 3 so it doesn't happen again

---

## Practice: Design These Systems

For each system below, write out:
1. Components and connections
2. Data flow
3. Bottlenecks at 10x scale
4. Trade-offs you made

```
1. Design a distributed secrets management system (like Vault)
2. Design a config distribution system (like Consul + config sync)
3. Design an alert aggregation system (like PagerDuty)
4. Design a deployment orchestration system (like ArgoCD or Spinnaker)
5. Design a service mesh traffic management system (like Istio)
6. Design a database migration system (like Liquibase or Flyway)
```

---

## DevOps System Design Checklist

```
Step 1: Clarify
□ How many services/nodes/users?
□ How much data per day?
□ What are the query patterns?
□ What's the latency requirement?
□ What happens when components fail?

Step 2: High-Level Design
□ Draw the components and connections
□ Identify the data flow
□ Choose managed services vs self-hosted
□ Plan for failure (what breaks?)

Step 3: Deep Dive
□ Where are the bottlenecks?
□ How do you scale each component?
□ What's the backpressure strategy?
□ How do you monitor it?

Step 4: Trade-offs
□ Availability vs consistency (AP or CP?)
□ Latency vs correctness
□ Complexity vs flexibility
□ Cost vs performance
```