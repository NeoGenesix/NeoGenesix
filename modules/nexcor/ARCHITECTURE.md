NeoGenesix NexCor — Architecture

## 1. Event Sourcing + CQRS

Every change to a message is a new event, not a mutation of an existing record. The read model is built by replaying events. This allows: a complete edit history, easy state rebuild, snapshot + replay for performance (a snapshot every 500 events or 1 hour — whichever comes first).

## 2. Graceful Degradation Matrix

| Component failed | System behavior |
|---|---|
| Secretary unavailable | Automatic transition to HITL level 3 instead of silently skipping risky actions |
| KMS unavailable | Fallback to a local KMS (for personal use — without mandatory AWS/Vault) |
| Redis unavailable | Undo Window fallback to PostgreSQL |
| Tower unavailable | Normal autonomous mode — not an emergency (Tower Requirements Reconciliation, Principle No. 0) |

## 3. Trust Passport — schema (reference)

```json
{
  "qc_verdict": {
    "status": "passed",
    "mode": "single_model",
    "models_compared": ["claude-sonnet-4"],
    "agreement_rate": null,
    "dissent_details": null,
    "qc_agent_id": "qc-krakow-alpha-01"
  }
}
```

`mode` explicitly indicates MVP (`single_model`) or Full (`multi_model`) — no ambiguity for code that reads this schema.

## 4. Cryptography

| Purpose | Technology | Rationale |
|---|---|---|
| Signatures | Ed25519 | Speed, compactness. **Not post-quantum resistant** — vulnerable to Shor's algorithm, like RSA/ECDSA. An acceptable risk for the MVP; crypto-agility is built in for replacement with CRYSTALS-Dilithium or another PQC algorithm later without rewriting the Trust Passport schema |

## 5. API Endpoints

### 5.1 Messages
```yaml
POST   /api/v2/conversations
GET    /api/v2/conversations/{id}
GET    /api/v2/conversations/{id}/events
POST   /api/v2/conversations/{id}/messages
GET    /api/v2/messages/{id}
GET    /api/v2/messages/{id}/history
POST   /api/v2/messages/{id}/edit
DELETE /api/v2/messages/{id}
```

### 5.2 HITL
```yaml
POST   /api/v2/hitl/tasks
GET    /api/v2/hitl/tasks
GET    /api/v2/hitl/tasks/{id}
POST   /api/v2/hitl/tasks/{id}/decisions
POST   /api/v2/hitl/batch
GET    /api/v2/hitl/sla/metrics
```

### 5.3 Undo
```yaml
POST   /api/v1/messages/{message_id}/undo
GET    /api/v1/messages/{message_id}/undo-status
```

### 5.4 Trust Passport & Audit
```yaml
GET    /api/v2/passports/{id}
GET    /api/v2/passports/{id}/verify
GET    /api/v2/audit/logs
GET    /api/v2/audit/logs/{id}/verify
GET    /api/v2/audit/reports
POST   /api/v2/audit/integrity-check
```

### 5.5 Federation (mTLS + office_id are mandatory)
```yaml
POST   /api/v2/federation/relay
POST   /api/v2/federation/incoming
GET    /api/v2/federation/peers
POST   /api/v2/federation/peers/{id}/trust
GET    /api/v2/federation/conflicts
```

## 6. Testing Strategy

| Level | Covers | Priority |
|---|---|---|
| Unit | Risk Score formula, Reputation algorithm, event handlers | Mandatory |
| Contract | Trust Passport schema validation, Ed25519 signature verification, API contracts | Mandatory |
| **Event Sourcing replay** | Rebuilding the read model from the event stream yields the same state as the direct path | **Mandatory — the riskiest part of the architecture** |
| Integration | Secretary ↔ QC ↔ Trust Engine ↔ HITL full cycle, degradation transitions | Mandatory |
| Chaos/degradation | Failure simulation, verification of the Graceful Degradation Matrix | Phase 2 |
| Load | Throughput/latency targets | Before production launch |

**Minimum "ready for handoff" criterion:** unit + contract + event-replay tests pass for HITL, Trust Passport, and Undo.

## 7. Tech stack

FastAPI + NATS (message bus) + Redis (Undo Window, cache) + PostgreSQL (event store).
