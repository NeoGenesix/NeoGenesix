NeoGenesix Archivum Prime — Security and GDPR compliance


**Status:** Consolidates the ecosystem's decisions as applied to a module whose core value proposition is complete immutability. This makes GDPR compliance here the most important and the most sensitive in the entire ecosystem.

---

## 1. Transport and infrastructure security

Inherited from the shared NeoGenesix standard (see CCA.io SECURITY_GDPR.md, section 1): mTLS for service-to-service, encryption at rest for the SQLite storage, an access audit log separate from the data itself, basic RBAC (office owner / Chronicler / external federated request).

## 2. The key legal tension: immutability vs the right to erasure

**A problem specific to Archivum Prime:** the module is designed to **delete nothing** (PRD success criterion §7: "no record can be changed after creation"). GDPR Art. 17 requires the possibility of erasing personal data upon request. These two requirements look incompatible — and that is exactly why an explicit, not a silent, decision is needed.

### 2.1 Resolution: PII never enters the immutable layer as plaintext

A two-layer approach (the same principle as in CCA.io, applied here with greater strictness due to the module's 100%-immutable nature):

- **An `archive_record` with direct personal identifiers is not created.** If an event concerns a specific person (e.g. a counterparty), the `archive_record` stores a reference (`pii_ref_id`) to a separate **PII vault**, not the identifier itself.
- **The PII vault** is the only place in the module where a true hard-delete is possible (with confirmation by the owner's password). Deleting a record from the vault turns the `pii_ref_id` in the `archive_record` into a "dead reference" — the archive record itself and its hash-chain remain physically unchanged (the event "something happened" remains documented), but the person linked to it is no longer identifiable.
- **Crypto-shredding** is an additional mechanism for cases where PII already entered the content of an `archive_record` before this delimitation was introduced (migration of existing data): encrypting the specific record with its own key; destroying the key makes the content unreadable without breaking the hash-chain.

### 2.2 Storage Limitation (Art. 5(1)(e))

**The module's rule:** an `archive_record` without direct PII references may be stored indefinitely (legitimate interest: an audit trail of the system's decisions — that is the very purpose of Archivum Prime). **PII vault records** — a mandatory retention period, with no "indefinitely" by default, set via the Constitution questionnaire when the office is created (the same mechanism that defines the Constitution's other parameters).

**An explicit difference from the initial decision (Reconciliation Addendum v4, §2a):** the previous decision "Archivum Prime with no baseline retention period" remains correct for operational `archive_record`s, but **does not automatically extend to the PII vault** — this delimitation clarifies, rather than cancels, the previous decision.

### 2.3 Right to data portability (Art. 20)

Export of all `archive_record`s in which the person figures via `pii_ref_id`, together with the corresponding data from the PII vault — in machine-readable JSON format.

## 3. What is NOT accepted without reservations

Identical to CCA.io's position (see CCA.io SECURITY_GDPR.md, section 3): the claim that crypto-shredding supposedly does not meet the essence of GDPR erasure is legally inaccurate under the "reasonably likely" standard (Recital 26). The mandatory nature of a DPO is contextual, not a universal requirement for personal use.

## 4. Kt/Kh profiling and personal data

Error profiling (who makes mistakes more often — the human or the system) is not in itself third parties' personal data — it is an internal metric of trust in the source of a decision within a single owner's account. It requires no separate GDPR consideration as long as it does not involve profiling the behavior of specific external people (counterparties, clients) — in that case, the same PII vault rules apply.

## 5. Backlog (does not block the MVP)

- ROPA, DPIA — as needed when entering B2B.
- A formal audit of the hash-chain implementation for side-channel metadata leakage (even if the content is hashed, the very fact of a record's existence and its timing may be sensitive).
