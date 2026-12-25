# CCA.io — Security and GDPR compliance


**Status:** Consolidates decisions from the NexCor Reconciliation Addendum v1 (§6.1) and a legal review (22 July 2026) — accepted items are marked separately from rejected ones.

---

## 1. Transport and infrastructure security

| Layer | Mechanism |
|---|---|
| Transport (service-to-service) | mTLS — a certificate for each module/office |
| Data at rest | Encryption of the SQLite file and the vector storage on disk |
| Access | Access audit log — every read/write to `memory_units` is recorded separately from the data itself |
| Authorization | Basic RBAC: separation of the "office owner" / "agent-cabinet" / "external federated request" roles |
| Embeddings | Generated locally (sentence-transformers) — no raw data leaves the device for memory processing |

## 2. GDPR — legal compliance

### 2.1 Storage Limitation (Art. 5(1)(e)) — separation of PII and operational data

**Legal gap found during review and accepted:** "indefinite storage by default" contradicts the GDPR requirement for a defined retention period for personal data.

**Decision:** separate two types of records:
- **PII (a person's personal data — name, email, other direct identifiers):** a retention period is **mandatory**, with no "indefinitely" by default. It is set via the Constitution questionnaire when an office is created.
- **`archive_record` without PII (operational decisions, an audit trail of system actions):** may be stored indefinitely on the basis of legitimate interest (audit, accountability, reproducibility of decisions) — this is no longer personal data in the legal sense of the GDPR, but operational history.

### 2.2 Right to erasure (Art. 17) — a two-layer approach

**Mechanism 1 — crypto-shredding (by default, for long-term K/P1 records):** each record is encrypted with its own key; destroying the key makes the record unreadable forever without breaking the integrity of the hash-chain.

**Legal correctness of this approach:** the GDPR (Recital 26) does not require the physical impossibility of recovery — the standard is "reasonably likely" (reasonably likely re-identification). Without the key, the data does not meet this standard. Regulators (e.g., the ICO in the United Kingdom) recognize crypto-shredding as equivalent to erasure when properly implemented.

**Mechanism 2 — a PII vault with real hard-delete (an additional layer for direct identifiers):** personal data is classified separately from `archive_record` and stored in an isolated, non-hashed table. Deletion from there is real and irreversible, and does not affect the integrity of the archive (because the vault is outside the hash-chain structure). Deletion is confirmed via a password, not a single button.

### 2.3 Right to be forgotten (Art. 17) and right to data portability (Art. 20)

**Legal gap, accepted:** previous versions of the documentation mentioned only "erasure", not the full scope of data subject rights.

**Decision:**
- **The right to be forgotten** is covered by the mechanisms in 2.2 (crypto-shredding + PII vault).
- **The right to data portability:** new mandatory functionality — export of all `memory_units` where the person is marked as `address_from` or as the subject of a PII record, in a machine-readable format (JSON) on request.

### 2.4 Protocol schema

Added to the `nexum-protocol` backlog: `gdpr_delete.schema.json` with two methods — `crypto_shred` (default, archive_record) and `hard_delete_pii_vault` (PII, requires password confirmation) — and `gdpr_export.schema.json` for the right to portability.

## 3. Review remarks not accepted (and why)

| Review remark | Why it is not accepted without reservations |
|---|---|
| "Crypto-shredding contradicts the essence of erasure because the data is technically recoverable" | Legally incorrect under the "reasonably likely" standard (Recital 26) — a correct implementation of crypto-shredding is recognized as equivalent to erasure |
| "The absence of a DPO is a critical gap" | A DPO is not always mandatory — it depends on the scale and type of processing. For personal use (not B2B) it is not yet a legal requirement; revisit when moving to B2B clients |

## 4. Remains in the backlog (does not block the personal-use MVP)

- Records of processing activities (ROPA)
- DPIA (Data Protection Impact Assessment) — already planned in the ecosystem roadmap (document 07, step 7.3) for B2B clients
- Appointment of a DPO — as needed, when scaling

## 5. Context Zones as additional privacy protection

Isolation of memory by sphere (for example, "Work" / "Personal") — prevents accidental context leakage between unrelated domains of the user's life, an additional layer on top of RBAC.

