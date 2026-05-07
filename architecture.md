---
prev: /how-it-works
next: /guide/
---

# Architecture

Oak Chain is a distributed content repository that bridges Ethereum's economic security with Oak's enterprise content model.

## Two Deployment Models

Oak Chain has two integration patterns because the constraints are actually different.

**Why two models?** We started with the hard constraints:

- **Constraint 1**: New apps don't need AEM's complexity → SDK model
- **Constraint 2**: Existing AEM customers can't migrate → Connector model
- **Constraint 3**: Both need the same validator infrastructure → Shared architecture

We do not force one path. The split is simple: SDK for net-new applications, Connector for entrenched AEM estates, one validator core underneath both.

<FlowGraph flow="two-models" :height="340" />

<div class="model-card">

### Model 1: Blockchain-Native Applications (Top Flow)

**For**: New applications built from scratch or modern web/mobile apps

<div class="integration-path">
**Integration Path**: `Application → Oak Chain SDK → Validators → Ethereum`
</div>

**How it works**:
- Applications use the **Oak Chain SDK** (JavaScript/TypeScript) to interact with validators
- SDK provides REST API client, wallet integration, and payment handling
- Content writes go directly to validators via HTTPS API
- Validators verify Ethereum payments and replicate via Raft consensus
- **Example**: EDS (aem.live), React apps, Next.js sites, mobile apps

**Best for**: 
- New projects without existing AEM infrastructure
- Modern JavaScript/TypeScript applications
- Edge Delivery Services (EDS) deployments
- Headless CMS architectures

</div>

<div class="model-card">

### Model 2: AEM Integration (Bottom Flow)

**For**: Existing Adobe Experience Manager customers

<div class="integration-path">
**Integration Path**: `AEM → Oak Chain Connector → Validators → Ethereum`
</div>

**How it works**:
- **Oak Chain Connector** installs as an AEM package (OSGi bundle)
- Uses Oak's **composite mount** pattern to mount `/oak-chain` read-only
- AEM authors continue using familiar JCR API and Sling patterns
- Connector handles segment gossip and wallet services
- Validators serve Oak segments via **`oak-segment-gossip`** (currently implemented as the `oak-segment-http` module)
- **Example**: Existing AEM 6.5, AEM Cloud Service, or custom Oak deployments

**Best for**:
- Organizations already running AEM
- Teams familiar with JCR/Sling APIs
- Migrating existing content to blockchain-backed storage
- Maintaining AEM workflows while adding blockchain provenance

</div>

<div class="shared-architecture">

### Shared Architecture

Both models share the same validator cluster and storage layer:

- **Validators**: Raft consensus cluster storing Oak segments
- **Ethereum**: Payment verification and economic security
- **IPFS**: Binary storage (validators store CIDs only, 46 bytes each)
- **Author IPFS**: Binaries live at the author's source, not in validators

</div>

<div class="key-insight">

**Key insight**: Validators keep **CIDs only** (46 bytes), not binaries. The binary stays with the author or pinning layer, which keeps validator state lean.

</div>

<div class="diagram-explanation">

### Understanding the Diagram

The diagram above shows both integration models side-by-side:

- **Top flow (Model 1)**: blockchain-native applications such as EDS connect directly to validators over HTTPS
- **Bottom flow (Model 2)**: existing AEM systems mount Oak Chain over `oak-segment-gossip` (peer-to-peer segment relay between clusters)
- **"Model 1" and "Model 2" labels**: visual labels only, not functional nodes in the data path
- **Shared IPFS node**: both models reference the same author-controlled binary storage

Both paths terminate at the same validator cluster and Ethereum layer. The difference is the entry surface, not the trust core.

</div>

---

## The Three Operational Planes

Oak Chain works best when you think of it as many sovereign validator
clusters, not one giant consensus mesh.

Operationally, each validator cluster behaves like an AEM/Oak fiefdom:

- one local Aeron consensus boundary
- one authoritative writable repository
- one wallet-ownership domain

Everything else is a separate plane.

```
┌─────────────────────────────────────────────────────────────┐
│  Plane 3: Discovery (Future Control Plane)                  │
│  Cluster announcements, registry, route hints               │
├─────────────────────────────────────────────────────────────┤
│  Plane 2: Cross-Cluster Reads                               │
│  Lazy read-only mounts, oak-segment-gossip                  │
├─────────────────────────────────────────────────────────────┤
│  Plane 1: Intra-Cluster Consensus                           │
│  Aeron cluster, local writes, authoritative repository      │
└─────────────────────────────────────────────────────────────┘
```

This page keeps the framing compact. The fuller visual companion is [Write Flow + Content Fabric](/write-flow-and-content-fabric).

<div class="layer-section">

## Plane 1: Intra-Cluster Consensus

**Aeron consensus is local to one authoritative cluster.**

Consensus never spans multiple clusters. A write must land on the cluster that
owns the wallet namespace. Inside that cluster:

- validators elect a leader
- the leader verifies the write and payment
- Aeron replicates the command to followers
- the local authoritative repository commits the change

Foreign-shard writes are redirected before they enter the wrong cluster's local
queue.

</div>

<div class="layer-section">

## Content Ownership

**Wallet address is the namespace root.**

```
/oak-chain/{L1}/{L2}/{L3}/0x{wallet}/...
```

- `{L1}/{L2}/{L3}` - First 6 hex chars of wallet (e.g., `74/2d/35`)
- `0x{wallet}` - Full Ethereum wallet address (owner)
- `{organization}` - Optional organization/brand scope below the wallet root
- `content/` - Standard AEM content root when used

**Example:**
```
/oak-chain/74/2d/35/0x742d35Cc6634c0532925a3b844bc9e7595f0beb/
    ├── PixelPirates/content/       ← Gaming brand
    ├── CryptoKitchenware/content/  ← eCommerce brand
    └── PersonalBlog/content/       ← Personal content
```

Only the wallet owner can write to their namespace. Self-sovereign, no central authority.

</div>

<div class="layer-section">

## Plane 2: Cross-Cluster Reads

**Remote clusters are mounted lazily and read-only.**

Every cluster can mount other clusters over `oak-segment-gossip` to build a
broader read view. Those remote mounts are:

- read-only
- outside Aeron
- allowed to fail without making the local authoritative shard unwritable

This is how the network gets a global content graph without turning all
clusters into one consensus system.

</div>

<div class="layer-section">

## Plane 3: Discovery (Future)

**Discovery is a separate control plane, not consensus.**

Discovery answers questions like:

- which clusters exist?
- which wallet prefixes do they own?
- where are their read endpoints?

It can later use signed announcements or gossip-style propagation, but it must
never become a hidden write or consensus path.

</div>

<div class="layer-section">

## Supporting Concerns

**Payment, economics, and visual naming are separate from the three planes.**

- Cluster = economic unit
- Internal node distribution is off-chain
- Payment verification via Ethereum smart contract

</div>

---

## Consensus Model

Oak Chain uses **Aeron Cluster** for Raft-based consensus.

That consensus scope is strictly local to one validator cluster. Cross-cluster
reads happen outside Aeron through lazy read-only mounts.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: Election timeout
    Candidate --> Leader: Wins election
    Candidate --> Follower: Loses election
    Leader --> Follower: Higher term seen
    Follower --> Follower: Heartbeat received
```

### Key Properties

| Property | Value |
|----------|-------|
| Consensus | Raft (leader-based) |
| Implementation | Aeron Cluster |
| Failover | < 5 seconds |
| Replication | Synchronous |
| State Machine | Deterministic |

### Write Flow

1. Client sends write proposal to any validator
2. Non-leaders redirect to leader
3. Leader validates Ethereum payment
4. Leader proposes to Aeron cluster
5. Followers acknowledge
6. Leader commits to Oak segment store
7. Leader responds to client

---

## Storage Architecture

**Why Oak segments?** The usual objection is that Oak does not scale this far. We think that confuses a product boundary with a physics boundary.

Oak segments are already immutable, append-only, and content-addressed. The real work is engineering around TB-scale stores: lazy segment fetching, hierarchical GC, and disciplined sync boundaries.

### Oak Segments

Content stored in Oak's TAR segment format:
- Immutable segments
- Append-only journal
- Cryptographic checksums
- JCR API compatibility

### IPFS Binaries

Large binaries stored in IPFS:
- Content-addressed (CID)
- Validators store CIDs in Oak
- Authors own binary storage
- Direct binary access pattern

```mermaid
graph LR
    subgraph Oak["Oak Segment Store"]
        META[Metadata<br/>+ CID reference]
    end
    
    subgraph IPFS["IPFS Network"]
        BIN[Binary Content]
    end
    
    META -->|CID| BIN
    
    style META fill:#627EEA,color:#fff
    style BIN fill:#4ade80,color:#000
```

---

## Cross-Cluster Mounts via `oak-segment-gossip`

Any Oak-based system can mount Oak Chain read-only via **Oak Chain Connector** (for AEM) or **Oak Chain SDK** (for other applications). The transport is `oak-segment-gossip` — a peer-to-peer segment relay served over HTTP, currently shipping as the `oak-segment-http` module in `jackrabbit-oak`.

<FlowGraph flow="aem-integration" :height="280" />

**Supported platforms**:
- Adobe Experience Manager (on-prem, AMS, AEMaaCS)
- Apache Sling
- Other Oak-based CMS/CRM systems

This enables horizontal read scaling without consensus overhead. See the [AEM Integration Guide](/guide/aem-integration) for setup instructions.

---

## Economic Model

### Payment Classes

| Class | ETH Price | USDC Price | Typical Fit |
|------|-----------|------------|-------------|
| **PRIORITY** | 0.01 ETH | 32.50 USDC | Premium or policy-sensitive flows |
| **EXPRESS** | 0.002 ETH | 6.50 USDC | General publishing |
| **STANDARD** | 0.001 ETH | 3.25 USDC | Cost-sensitive bulk and archive flows |

### Payment Flow

1. Author pays smart contract
2. Transaction recorded in Ethereum epoch
3. Validator verifies payment via Beacon Chain API
4. Write proceeds after verification

After verification, writes enter an adaptive packing buffer and release into Aeron according to live system capacity.

---

## Next Steps

- [Run a Validator](/operators/) - Join the network
- [Quick Start](/guide/) - Get running locally
- [FAQ](/faq) - Common questions answered
