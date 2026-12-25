NeoGenesix NexCor — Use Case Scenarios

## Scenario 1: HITL escalation through all 4 levels

**Situation:** a Cabinet proposes a financial action with medium risk (risk score 0.6).

**What NexCor does:**
1. The action is created as level 2 (Approval) — the owner has 30 sec – 5 min to react.
2. The owner does not respond in time → automatic escalation to level 3 (Intervention) — now a full comment is required, waiting time 1–4 hours.
3. Another timeout → level 4 (Escalation) — up to 24 hours (or another policy specified in the Constitution — §3 of the PRD).
4. If that is also exhausted — the action is automatically rejected, and the event is logged with a full audit trail.

**Result:** no action is performed silently due to being ignored — the system always chooses inaction over risk when a human is unavailable.

---

## Scenario 2: "Automatic trust" reduces the frequency of requests

**Situation:** the "Analyst" Cabinet performs actions for three months in a row without a single rejected request.

**What NexCor does:**
1. `auto_trust_enabled = true` in this Office's Constitution.
2. The Reputation algorithm records a consistently high level of trust in this Cabinet.
3. The HITL level for this Cabinet's standard actions gradually decreases (for example, from Approval to Notification).
4. If the owner turns off `auto_trust_enabled`, the system returns to the standard levels regardless of history.

**Result:** trust is calibrated automatically, but remains fully under the owner's control through a single switch.

---

## Scenario 3: Federation request without a valid certificate

**Situation:** someone tries to send a request to `/api/v2/federation/relay`, impersonating another Office.

**What NexCor does:**
1. The mTLS handshake fails (there is no valid certificate for the declared `office_id`).
2. The request is rejected at the transport level, before any business logic.
3. The attempt is logged as a security event in the audit log.

**Result:** it is impossible to forge the origin of a federation message without compromising the certificate itself.

---

## Scenario 4: Event Replay after a failure

**Situation:** the NexCor service restarts after a crash; the current state of conversations needs to be restored.

**What NexCor does:**
1. Instead of reading a stale read model, the system finds the latest snapshot (no older than 500 events or 1 hour).
2. It replays the events from the event store from the snapshot to the current moment.
3. The read model is restored to exactly the same state as before the failure — Event Sourcing guarantees a deterministic result.

**Result:** no action or message is lost in a technical failure — which is exactly why event-replay tests are marked as the most critical testing priority (ARCHITECTURE.md, §6).

