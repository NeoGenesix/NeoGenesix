PRD: NeoGenesix NexCor

**Status:** Final consolidated document — replaces NexCor Technical Specification v2.1–v2.3 and NexCor Reconciliation Addendum v1.

---

## 1. Product overview

NexCor is the communication core of the NeoGenesix ecosystem: message processing, the HITL system, the Trust Passport, and decision auditing. All inter-Cabinet and inter-Office communications pass through NexCor or conform to its schemas (even when physically implemented in another module).

## 2. HITL — 4 levels (System SLA / Human Response SLA are separate)

| Level | Name | System SLA | Human Response SLA | System action |
|---|---|---|---|---|
| 1 | Notification | instantly | not required | The action has already been performed; the notification is informational |
| 2 | Approval | < 1 sec | 30 sec – 5 min | After a timeout — escalation to level 3 |
| 3 | Intervention | < 1 sec | 1–4 hours | Full editing + a mandatory comment; escalation to level 4 after a timeout |
| 4 | Escalation | — | up to 24 hours (see §3, configured) | Automatic rejection of the action on timeout, with a full audit trail |

**Undo Window:** level 2 — 30 sec, level 3 — 60 sec to cancel an already confirmed action. Level 4 — no Undo Window; the decision is executed immediately.

**"Automatic trust":** the `auto_trust_enabled` switch (true/false) in the Office Constitution. When `true`, the HITL level may be lowered for Cabinets with a high trust history. When `false`, the system always asks for confirmation at the configured levels, regardless of history.

## 3. Level 4 timeout — the Office owner's choice

Not a single "default" decision — three options in the Constitution questionnaire:

1. **Strict 24-hour timeout** (default) — after 24 hours the action is automatically rejected.
2. **Custom timeout** — the owner sets their own number of hours.
3. **Delegation to a deputy** — another person can confirm instead of the owner if the owner is unavailable.

Constitution field: `l4_timeout_policy` (`strict_24h` / `custom_hours: N` / `delegate_to: <backup_contact>`).

## 4. Trust Passport

The reference full schema (30+ fields: trust score, freshness, priority, QC status, source). Formalized as `nexum-protocol/trust_passport.schema.json`. The Office Constitution affects only 3 "knob" parameters (`min_threshold`, `qc_layer_enabled`, `escalation_threshold`) — it does not duplicate the full schema, but tunes several of its indicators.

## 5. QC Layer — MVP vs Full

| Mode | When | Behavior |
|---|---|---|
| **MVP (default)** | Phase 1 | Single-model self-check: `qc_verdict.mode = "single_model"`, `models_compared` contains one model, `agreement_rate` does not apply |
| **Full** | Phase 2+, selectively (e.g. only for risk level 3+) | Multi-model cross-verification, `agreement_rate` is calculated as the share of models that agreed |

## 6. Policy hierarchy — the Tower proposes, it does not override

**Before (outdated wording):** "Thresholds are configured per-Office via Tower Federation policy".

**Now:** Thresholds are defined by the Office Constitution. If the Constitution does not specify a particular threshold, NexCor uses the default from the Tower policy proposal, applied only after HITL confirmation by a human. The Tower never overrides what the Constitution has already defined (Tower Requirements Reconciliation, §0).

## 7. Retention

No hardcoded "7 years by default". The retention period is set by the Office Constitution (the same questionnaire that defines the other parameters). If not specified, operational data without PII may be retained indefinitely (legitimate audit interest); personal data receives a mandatory period (see SECURITY_GDPR.md).

## 8. Federation API

`/api/v2/federation/relay` and related endpoints require an mTLS certificate + verification of conformity with the declared `office_id`.

## 9. API Endpoints (summary)

Messages, HITL, Undo, Trust Passport & Audit, Federation — the full list is in ARCHITECTURE.md.

## 10. Testing Strategy

Unit, contract (schema validation), **event-replay** (the riskiest part of the Event Sourcing architecture), integration, chaos/degradation, load — details in ARCHITECTURE.md.

## 11. Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**
