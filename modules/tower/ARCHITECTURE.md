NeoGenesix Tower — Architecture


## 1. The Tower as an office

The same pattern as NeoGenesix Office: a Secretary (gateway) + cabinet-contracts. The reference implementation of Secretary-Border from NexCor applies here as well — the Tower does not invent its own type of coordinator.

The Tower's own Constitution has two parts:
- **Immutable:** the red lines (C-2) — they never change, not even by the owner of the Tower.
- **Variable:** operational parameters (rate limits, snapshot frequency, etc.).

## 2. Local-first for the Tower as well

The Tower has its own SQLite + hash-chain — it does not rely on external storage for its own state. This is consistent with the principle applied to every module of the ecosystem: no single point of failure.

## 3. Event Sourcing of Tower decisions

Analogous to the NexCor Event Store (§10). The event types use **terminology consistent with the principle "The Tower is a notary, not a judge":**

| Event | What it means | Who actually "decides" |
|---|---|---|
| `TowerPolicyProposed` | The Tower proposed a default where the Constitution is silent | A human confirms through HITL — not the Tower |
| `TowerConflictEscalated` | A conflict between offices was detected and escalated to a human | A human decides on the merits |
| `TowerConflictResolved` | A decision on the conflict **already made by a human** was recorded | The human — the Tower only documents the result |
| `TowerSkillApproved` | A Skill Hunter request was successfully verified | Verification is a technical fact, not a judgment |
| `TowerRelayProcessed` | A message was relayed between offices | A technical routing action |

**Note:** the previous version of the requirements used `TowerArbitrationDecided` — renamed to `TowerConflictEscalated`/`TowerConflictResolved` so that the event name does not imply that the Tower itself decides the dispute on the merits (A-10, Tower Requirements Reconciliation).

## 4. Snapshot policy

Analogous to NexCor: 500 events / 1 hour / 10 MB — whichever comes first. With a larger number of offices served, the snapshot frequency may be increased.

## 5. Zero-knowledge relay

```
Office A (encrypts with DEK_A) ──> Tower (sees only content_hash + metadata) ──> Office B (decrypts with DEK_B)
```

The Tower signs the `content_hash` to notarize the fact of transfer — it never sees or stores the decrypted contents or the decryption keys (DEKs) of any office.

## 6. Network security

**Corrected:** the previous wording "VPS + Tailscale + SSL" has been replaced with the standard agreed with NexCor §6.3 — **WireGuard + TLS 1.3**. One transport stack for the entire federation, not two different ones per module.

## 7. Rate limiting and idempotency

- Idempotency keys — duplicate requests are ignored.
- Vector clocks — for resolving concurrent writes between offices.
- Timestamp validation — protection against replay attacks.
- TTL/hop-limit — protection against infinite routing loops.

## 8. Certificate Authority

The Tower issues and revokes mTLS certificates for offices (auth gateway, A-11/C-8), or delegates this function to an external CA. Every federation request (`/api/v2/federation/*` in NexCor) requires a valid certificate matching the claimed `office_id`.

## 9. Resource budget

The Tower core is ≤ 500MB RAM under a load of 7 offices (B-7, acceptance criterion).
