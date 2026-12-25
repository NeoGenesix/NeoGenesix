# CCA.io — Use case scenarios


## Scenario 1: Memory that survives a session

**Situation:** a solo entrepreneur mentions to an AI agent three times in a month that they work in the format "weekly call with client X on Tuesdays at 15:00".

**What CCA.io does:**
1. Level A records a contextual signal — the topic has recurred 3+ times → priority is raised automatically.
2. Level B creates a node of type `agreement`, source `Kh` (the human said it directly).
3. In the next conversation about client X, Level C pulls this fact into context without the human repeating it manually.
4. Because it is an `agreement`, the record migrates to long-term memory (Type rule, PRD §4) regardless of access frequency.

**Result:** the agent "remembers" the arrangement without manual repetition, even in a new session.

---

## Scenario 2: Kh vs Kt conflict

**Situation:** an autonomous system (Kt) previously determined the optimal advertising budget — $500/week. The human (Kh) manually changes this to $300/week due to changed circumstances.

**What CCA.io does:**
1. Level B detects a logical contradiction between the new `Kh` node and the existing `Kt` node → a conflict node is created, the old record is not deleted automatically.
2. The new `Kh` record receives `P1`, `confidence = 1.0`.
3. At the next reference to the budget topic, the agent initiates verification: "Earlier the system determined $500, you indicated $300 — which is current?"
4. After confirmation: the `Kt` record is archived, lifeforce -0.5; the `Kh` record becomes the truth anchor, lifeforce +0.2.
5. The Kt error profile for the "budget decisions" category is updated — next time the system will be more cautious on this topic.

**Result:** no data is lost silently, and the system learns to trust Kt less precisely in the areas where it actually made mistakes.

---

## Scenario 3: Request to erase personal data (GDPR)

**Situation:** a counterparty whose contact details ended up in CCA.io as part of business correspondence sends an erasure request (Art. 17 GDPR).

**What CCA.io does:**
1. The system identifies all `memory_units` where this person appears as a PII subject.
2. Direct identifiers (name, email) are in the PII vault, separate from the hash-chain. Deletion is confirmed with the office owner's password.
3. Operational records related to this interaction but without direct PII identifiers (for example, "delivery agreed for the next quarter") remain as an `archive_record` under the legitimate interest of audit, without violating the person's rights, since they no longer identify them directly.
4. Crypto-shredding is applied to K/P1 records where PII is woven into the content — the key is destroyed, the hash-chain remains intact, and the content becomes unreadable.

**Result:** the right to erasure is fulfilled, while the integrity of the system's audit trail is not violated.

---

## Scenario 4: Natural forgetting of background noise

**Situation:** over a month, the system accumulates hundreds of technical logs (type `E`, priority `P5`) — API call timestamps, routine system events.

**What CCA.io does:**
1. Level D tracks the lifeforce of each record — background logs receive no confirmations or repeated accesses.
2. After 30 days without access, lifeforce falls below 0.3.
3. Priority rule (PRD §4): `P5` is compressed aggressively already at the first transition to `A3` (14 days – 3 months).
4. Records are either compressed into a short summary or deleted (not pinned, not a K type — no legal or audit restrictions).

**Result:** the system is not cluttered with technical noise, preserving resources for truly important data — without manual "cleaning" by the user.

