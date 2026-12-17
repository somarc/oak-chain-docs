---
prev: /segment-gc
next: /guide/auth
---

# API Reference

Oak Chain has three HTTP layers that must not be conflated.

## Why This Matters

If you blur validator source routes, local-only routes, and edge-owned upstream routes, you will publish the wrong contract and build the wrong client.

## What You'll Prove

- You can identify which validator routes are governed source routes.
- You can keep local UI and diagnostic surfaces out of upstream product contracts.
- You can tell when a route exists on the validator but is not yet published upstream.

## Next Action

Start with `Published Specs`, then use the taxonomy below before wiring any browser, CLI, or automation client.

## Contract Boundary

`jackrabbit-oak` owns the validator-native runtime surface.

`oak-chain-edge-worker` owns the canonical upstream `/ops/v1/*` contract.

Local UI, browser, and diagnostic routes on the validator are allowed, but they are not product-contract authority.

## Published Specs

- Canonical upstream `/ops/v1/*`: [openapi.yaml](/openapi.yaml)
- Governed validator source routes: [openapi-validator-source.yaml](/openapi-validator-source.yaml)
- Live validator taxonomy feed: `GET /v1/index`

`/openapi.yaml` now documents the edge-owned upstream contract only.

`/openapi-validator-source.yaml` documents the governed validator routes that upstream composition is allowed to consume.

`/v1/index` remains the live local manifest, not the canonical publication artifact.

## Authentication

Validator token auth and edge auth are separate controls.

On the validator, only `GET /health` and `GET /health/local` are served without a token, so monitors and peer probes keep working during boot and failure.

All other validator routes honor the validator bearer token when `OAK_VALIDATOR_AUTH_TOKEN` is configured. This includes `/v1/ops/snapshots/{health,runtime,storage}`, which were public before.

On the edge adapter, `/ops/v1/*` accepts a bearer token when `OPS_API_AUTH_TOKEN` is configured, and `/ops/v1/runtime/*` can require the stricter runtime token when `OPS_RUNTIME_AUTH_TOKEN` is configured.

## Validator Taxonomy

### `source`

These are the governed validator-native routes that runtime code emits with stable `contractVersion` markers and that upstream composition may consume.

```text
/v1/consensus/leader
/v1/consensus/status
/v1/ops/snapshots/health
/v1/ops/snapshots/runtime
/v1/ops/snapshots/storage
/v1/ops/snapshots/cluster
/v1/ops/snapshots/replication
/v1/ops/snapshots/queue
/v1/proposals/queue/stats
/v1/proposals/release-flow
/v1/settlement/proposals/{proposalId}
/v1/settlement/transactions/{transactionHash}
/v1/explorer/summary
/v1/explorer/wallets/{walletAddress}
/v1/explorer/content/nav
/v1/explorer/content/clusters/{clusterId}/tree
/v1/explorer/content/clusters/{clusterId}/node
/v1/explorer/content/clusters/{clusterId}/provenance
/v1/config
/v1/events/recent
/v1/events/stats
/v1/blockchain/config
/v1/gc/status
```

This list matches the `source` entries that `/v1/index` reports after the step B API surface change (`jackrabbit-oak` branch `fix/api-surface-step-b`, from trunk `15697cd70d`). `/v1/config` (contract `config.v1`, somarc/jackrabbit-oak#30) replaces the five `/v1/config/osgi*` routes.

### `local-ui`

These routes are validator-local browser surfaces for on-box operators.

```text
/
/api-browser
/explorer
/console/configMgr
```

### `local-diagnostic`

These routes expose useful local detail, but they are not canonical upstream product contracts.

```text
/v1/index
/health
/health/local
/metrics
/journal.log
/manifest
/gc.log
/segments/*
/api/explore
/api/blob/{blobId}
/api/cid/{oakBlobId}
/api/cid/reverse/{cid}
/api/cid/stats
/api/cid/gateway/{oakBlobId}
/v1/aeron/cluster-state
/v1/events/stream
```

### `internal`

These routes are mutation, registration, and on-box query surfaces.

```text
/v1/propose-write
/v1/propose-delete
/v1/proposals/{proposalId}/status
/v1/wallets/content
/v1/register-client
/v1/peers
/v1/ops/operations/{operationId}
/v1/binary/download-url/{blobId}
/v1/ops/ipfs/health
/v1/ops/ipfs/verify
```

### Removed Routes

The step B API surface change removed these validator routes. Use the replacement instead.

| Removed | Use instead |
|---|---|
| `GET /v1/aeron/replication-lag` | `GET /v1/ops/snapshots/replication` (same fields under `data`) |
| `GET /v1/aeron/raft-metrics` | `GET /v1/consensus/status` (`currentTerm`, `isLeader`, `currentLeader`, `reachableValidators`, `allFollowers`) |
| `GET /v1/aeron/node-status` | `GET /v1/aeron/cluster-state` (`validatorIdentities`, role, member data) |
| `GET /v1/aeron/leadership-history` | `GET /v1/aeron/cluster-state` field `leadershipHistory` (last 10 changes, oldest first) |
| `GET /health/deep` | `GET /v1/ops/snapshots/runtime` and `GET /v1/ops/snapshots/storage` (token) |
| `GET /health/cluster` | `GET /v1/ops/snapshots/health` (token); its `data` includes `hasQuorum` |
| `GET /v1/head` | `GET /health` field `latestHead`, or storage snapshot `data.fileStore.latestHead` |
| `GET /v1/proposals/pending/count` | `GET /v1/proposals/queue/stats` field `pendingCount`, or queue snapshot `data.pendingCount` |
| `GET /v1/wallets/stats` | `GET /v1/explorer/wallets/{walletAddress}` (`meta`). The all-wallets listing has no replacement. |
| `GET /dashboard` | `GET /` |
| `GET /v1/explorer/proposals/{proposalId}` | `GET /v1/proposals/{proposalId}/status` (same fields, no explorer envelope; answers from replicated state after failover) |
| `GET /v1/ops/events/stream` | `GET /v1/events/stream?format=ops` (same output) |

### Payload Changes

`GET /health` no longer contains `sharding`. Read `data.sharding` from `GET /v1/ops/snapshots/health` (token).

`GET /health` keeps `success`, `status`, `timestamp`, `unhealthyReason` (when unhealthy), `clusterHealthy`, `reachableCount`, `totalMembers`, `quorumSize`, `currentRole`, `blobStoreType`, `blobStoreActive`, `latestHead`, and `latestEpochSeen`.

Queue stats no longer contain `backpressureStats`. This applies to `/v1/proposals/queue/stats`, the `/v1/ops/snapshots/queue` `data`, and the explorer summary `queue.compact`. Read the structured fields instead: `backpressurePendingCount`, `backpressureMaxPending`, `backpressureActive`, `backpressureSentCount`, and `backpressureAckedCount`. The validator never emits `pendingEpochStats`.

`GET /v1/explorer/summary` no longer contains `queue.raw`. `queue.compact` stays.

## Canonical Upstream `/ops/v1/*`

The current edge worker publishes the following upstream contract today.

```text
/ops/v1/overview
/ops/v1/header
/ops/v1/network
/ops/v1/cluster
/ops/v1/raft
/ops/v1/replication
/ops/v1/queue
/ops/v1/signals
/ops/v1/durability
/ops/v1/health
/ops/v1/proposals
/ops/v1/proposals/queue/stats
/ops/v1/proposals/release-flow
/ops/v1/proposals/epochs
/ops/v1/explorer/summary
/ops/v1/explorer/release-flow
/ops/v1/explorer/proposal/{proposalId}
/ops/v1/explorer/wallets/{walletAddress}
/ops/v1/runtime/aeron
/ops/v1/runtime/media-driver
/ops/v1/runtime/storage
/ops/v1/runtime/blobstore
/ops/v1/runtime/metrics
/ops/v1/config
/ops/v1/events/recent
/ops/v1/events/stats
/ops/v1/transactions/summary
/ops/v1/transactions/{transactionId}
/ops/v1/finality
/ops/v1/tarmk
/ops/v1/tar-chain
/ops/v1/blockchain/config
/ops/v1/gc/status
```

Every upstream response is wrapped by the edge adapter in a top-level envelope with `version`, `generatedAt`, `clusterId`, and `data`.

Raw validator-local routes such as `/v1/aeron/*`, `/health/local`, `/api/*`, `/metrics`, `/journal.log`, `/manifest`, `/segments/*`, `/api-browser`, `/explorer`, `/console/configMgr`, and `/v1/index` are not canonical upstream product contracts.

## Recommended Query Order

1. Start at `/ops/v1/*` for every non-local client, browser, or product-facing integration.
2. Drop to validator source routes only when you control the validator directly or you are implementing the edge adapter itself.
3. Use local-diagnostic and internal routes only for on-box investigation, signed mutation flows, or runtime compatibility work.

## Validator Source Query Set

```bash
# Canonical source truth (set TOKEN to the validator token)
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/consensus/leader | jq .
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/consensus/status | jq .
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/ops/snapshots/cluster | jq .
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/ops/snapshots/queue | jq .
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/ops/snapshots/replication | jq .
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/ops/snapshots/runtime | jq .
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8090/v1/ops/snapshots/storage | jq .
```

## Upstream Query Set

```bash
# Canonical remote contract
curl -s http://127.0.0.1:8787/ops/v1/cluster | jq .
curl -s http://127.0.0.1:8787/ops/v1/queue | jq .
curl -s http://127.0.0.1:8787/ops/v1/replication | jq .
curl -s http://127.0.0.1:8787/ops/v1/durability | jq .
curl -s http://127.0.0.1:8787/ops/v1/finality | jq .
```

For signal interpretation guidance, see [Oak Chain Primary Signals](/guide/primary-signals).
