---
prev: /guide/
next: /guide/proposal-flow
---

# Consensus Model

Oak Chain's consensus boundary sits between *signed write intent* and *persisted Oak segment store*. Every accepted write crosses this boundary; nothing else in the architecture replays the same log. **Aeron Cluster** (Raft over Aeron's kernel-bypass messaging) was chosen because the boundary has to be cheap enough to live in the AEM write path without dominating tail latency — and deterministic enough that mounted downstream Oak instances can trust the output without re-validating it.

The whole stack operates **below JCR**. Validators produce segments, not nodes; AEM-the-application sees normal Oak content through the mount, exactly as it would over any other NodeStore. Cryptographic provenance — Raft term, commit index, validator signature, payment proof — is segment-resident, surfaced for operators through `oak-segment-consensus` tooling and the validator's own observability routes, not as JCR properties.

The route hierarchy below distinguishes **source truth** (`/v1/consensus/*`, `/v1/ops/snapshots/*`) from **local diagnosis** (`/v1/aeron/*`) from **edge-composed upstream** (`/ops/v1/*`). Read the role and write-path diagrams first, then query source routes before reaching for local diagnostic or upstream views.

## Contract Boundary

Consensus truth starts at the validator-native source routes.

Use `/v1/consensus/leader` and `/v1/consensus/status` for normalized leader and role state.

Use `/v1/ops/snapshots/{cluster,queue,replication,runtime}` for governed consensus-adjacent observability.

Treat `/v1/aeron/*` and `/health/deep` as local diagnostic detail.

Treat `/ops/v1/*` as the edge-owned remote contract built from source routes, not as a second consensus engine.

## Why Aeron?

| Requirement | Aeron Solution |
|-------------|----------------|
| Low latency | Kernel-bypass networking |
| Deterministic | Replay-based state machine |
| Proven | Used in production at scale |
| Failover | Sub-5-second leader election |

**Kernel-bypass networking.** Aeron uses shared-memory IPC and userspace UDP polling, avoiding the syscall overhead that traditional TCP-based consensus implementations (etcd over gRPC, Zookeeper over TCP) incur per heartbeat and per replicated entry. At AEM-scale write volumes — content updates batched across an authoring session, asset ingestion bursts — this is the difference between "consensus is invisible to the author" and "every save round-trips through a kernel context switch."

**Replay-based state machine.** Aeron Cluster commits an ordered log; followers don't receive cluster *state*, they receive cluster *commands* and execute them in identical order. The output is therefore deterministic by construction: given the same log, every validator's Oak segment store converges to byte-identical state. This is what makes any validator a trustworthy mount source — they're all equivalent.

**Proven at scale.** Aeron came out of Real Logic's work in financial trading systems, where the failure mode for non-determinism is "your trade settles at a different price than your counterparty thinks." The same property — ordered, replicated, replayable command log — is what makes it appropriate for content authorization, where the failure mode is "your AEM author's signed write produces inconsistent committed state across the cluster."

**Sub-5-second failover.** Election timeout default 1000 ms, heartbeat 200 ms. A leader failure blocks new proposals for the duration of the election; existing committed writes are unaffected. From the AEM writer's perspective this manifests as a brief write-path stall — not data loss, not split-brain.

## How It Works

### Roles

```mermaid
graph LR
    L[Leader] -->|Replicates| F1[Follower 1]
    L -->|Replicates| F2[Follower 2]
    C[Client] -->|Writes| L
    C -.->|Redirected| F1
    C -.->|Redirected| F2
```

- **Leader**: Accepts writes, proposes to cluster, and publishes normalized leader state.
- **Follower**: Replays the same ordered log and can expose the same source status routes.
- **Candidate**: Temporary election role during leadership transfer.

### Write Path

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    participant Oak as Oak Store

    C->>L: POST /v1/propose-write
    L->>L: Validate signature
    L->>L: Verify payment
    L->>F1: Aeron: Propose
    L->>F2: Aeron: Propose
    F1->>L: ACK
    F2->>L: ACK
    L->>Oak: Commit
    L->>C: 200 or 202
```

### Leader Election

When the leader fails:

1. Followers detect missing heartbeats.
2. One follower becomes **candidate**.
3. The candidate requests votes from peers.
4. A majority vote elects the new **leader**.
5. Source routes converge on the new leader, and the edge contract follows them.

**Failover time**: typically under five seconds in the current Aeron configuration.

## Deterministic State Machine

All validators execute the same operations in the same order.

```java
public void onSessionMessage(ClientSession session,
                             long timestamp,
                             DirectBuffer buffer) {
    WriteProposal proposal = decode(buffer);
    nodeStore.merge(proposal.path, proposal.content);
}
```

Given the same replicated log, validators converge on the same Oak segment-store state.

## How Consensus Reaches Existing AEM Repositories

Validators don't extend JCR — they live below it. The cluster's job ends at producing a **consensus-validated Oak segment store**. That store is then *mounted* into existing AEM repositories via Apache Jackrabbit Oak's `CompositeNodeStore` at the NodeStore layer, with **`oak-segment-gossip`** (currently served over `oak-segment-http`) as the protocol that gossips segments between clusters.

```mermaid
graph TB
    subgraph aem[Existing AEM]
      sling[Sling / JCR API]
      composite[CompositeNodeStore]
      local[Local Oak NodeStore]
    end
    subgraph cluster[Validator Cluster]
      raft[Aeron Cluster - Raft]
      seg[Consensus-validated Oak segment store]
    end
    sling --> composite
    composite -->|standard paths| local
    composite -->|mounted subtree| seg
    raft -->|commits| seg
```

AEM-the-application sees nothing new. Sling resolves resources, JCR queries return nodes, indexes index — exactly as they would over any other Oak NodeStore. The cryptographic guarantees live one layer below, in segment metadata, surfaced for operators through `oak-segment-consensus` tooling and the validator's source-truth routes.

This is the load-bearing claim of the integration model: an existing AEM deployment adopts Oak Chain by mounting a subtree, with **zero application-side change required** and **full segment-level provenance available to operators**. Validated empirically — multi-cluster configurations (3-node and 5-node Aeron clusters) compositely mount each other's segment stores via `oak-segment-gossip` and converge to identical observable state under load.

## Observation Order

### 1. Source Truth

Use these first when you need authoritative consensus state from the validator.

```bash
curl -s http://127.0.0.1:8090/v1/consensus/leader | jq .
curl -s http://127.0.0.1:8090/v1/consensus/status | jq .
curl -s http://127.0.0.1:8090/v1/ops/snapshots/cluster | jq .
curl -s http://127.0.0.1:8090/v1/ops/snapshots/queue | jq .
curl -s http://127.0.0.1:8090/v1/ops/snapshots/replication | jq .
```

### 2. Local Diagnosis

Use these only when the normalized source routes are not enough.

```bash
curl -s http://127.0.0.1:8090/v1/aeron/cluster-state | jq .
curl -s http://127.0.0.1:8090/v1/aeron/raft-metrics | jq .
curl -s http://127.0.0.1:8090/v1/aeron/node-status?nodeId=0 | jq .
curl -s http://127.0.0.1:8090/v1/aeron/replication-lag | jq .
```

### 3. Canonical Upstream

Use these for remote dashboards, operators, and product-facing read models.

```bash
curl -s http://127.0.0.1:8787/ops/v1/cluster | jq .
curl -s http://127.0.0.1:8787/ops/v1/queue | jq .
curl -s http://127.0.0.1:8787/ops/v1/replication | jq .
curl -s http://127.0.0.1:8787/ops/v1/durability | jq .
curl -s http://127.0.0.1:8787/ops/v1/finality | jq .
```

## Configuration

### Cluster Members

```bash
export AERON_CLUSTER_MEMBER_ID=0
export AERON_CLUSTER_MEMBERS=0,localhost:20000,localhost:20001,localhost:20002|1,localhost:20010,localhost:20011,localhost:20012|2,localhost:20020,localhost:20021,localhost:20022
```

### Timeouts

| Parameter | Default | Description |
|-----------|---------|-------------|
| `election.timeout.ms` | 1000 | Time before a follower starts an election |
| `heartbeat.interval.ms` | 200 | Leader heartbeat frequency |
| `session.timeout.ms` | 5000 | Client session timeout |

## Failure Scenarios

### Leader Failure

1. Followers detect timeout.
2. Election occurs.
3. A new leader is elected.
4. Source routes converge, and the edge contract follows the new leader.

### Follower Failure

1. The leader continues with the remaining quorum.
2. The failed follower rejoins via snapshot and replay.
3. Local diagnostic routes can show lag during catch-up, but source snapshots stay the primary contract.

### Network Partition

1. The minority partition cannot elect a leader.
2. The majority partition continues.
3. The minority rejects writes because quorum is unavailable.
4. Source routes and edge composition recover once the partition heals.

## Monitoring

Use `/v1/consensus/leader` for normalized leader lookup.

Use `/v1/ops/snapshots/runtime` for governed runtime state.

Use `/v1/aeron/*` only when you need raw local diagnostic detail.

```bash
curl -s http://localhost:8090/v1/consensus/leader | jq .
curl -s http://localhost:8090/v1/ops/snapshots/runtime | jq .
curl -s http://localhost:8090/v1/ops/snapshots/queue | jq .
```

### Prometheus Metrics

| Metric | Description |
|--------|-------------|
| `aeron_cluster_role` | Current role |
| `aeron_cluster_term` | Current Raft term |
| `aeron_cluster_commit_index` | Committed log index |
| `aeron_cluster_election_count` | Number of elections |

## Next Steps

- [Proposal Flow](/guide/proposal-flow)
- [Primary Signals](/guide/primary-signals)
- [Run a Validator](/operators/)
