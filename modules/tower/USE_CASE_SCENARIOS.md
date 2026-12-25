NeoGenesix Tower — Use case scenarios


## Scenario 1: Notarization of an inter-office message (the Deep Treasury case)

**Situation:** the "Peaky Blinders" office records an anomaly — the APY of the Pendle USDC/ETH pool has fallen from 12.3% to 7.4% in 6 hours.

**What the Tower does:**
1. Receives a verification request from the office — checks through the Pendle API (A-2).
2. Forms a Trust Passport (94% trust, critical priority).
3. Forwards the warning to the Secretary of the "Deep Treasury" office (`TowerRelayProcessed`) — notarizes the fact of transfer without reading the contents any deeper than needed for routing.
4. Deep Treasury passes the data to the "Risk Manager" cabinet; the position status changes to "Monitoring".
5. Archivum Prime records the event and proposes adding Dune Analytics for future analysis.

**Result:** the Tower acted as a pure notary-forwarder — coordination took place without any independent judgment about what to do with the information.

---

## Scenario 2: Policy proposal when the Constitution is silent

**Situation:** a new office has just been created, and the owner has not yet specified an explicit risk threshold for financial operations in the Constitution.

**What the Tower does:**
1. Detects the gap — the Constitution is silent on this parameter.
2. Publishes `TowerPolicyProposed` with a network default (for example, $500 for mandatory HITL confirmation).
3. The Office receives the proposal but **does not apply it automatically** — a HITL request is generated through NexCor.
4. The owner confirms (or changes) the proposed value.
5. Only after confirmation does the parameter become active in that particular office.

**Result:** the Tower helped the new office quickly obtain a working default without violating the principle "The Constitution is the absolute will of the owner".

---

## Scenario 3: Escalation of a conflict between offices

**Situation:** Office A claims that a Trust Passport from Office B looks suspicious (low trust in the source). Office B insists that the data is correct.

**What the Tower does:**
1. An attempt at technical resolution within 30 seconds — if the conflict can be checked objectively (for example, by verifying against an independent external source such as the Pendle API), the Tower confirms the fact and closes the question without human involvement.
2. If the conflict is a clash of judgments (the Trust Passports were compiled by different people, and there is no external way to check who is right) — immediate escalation: `TowerConflictEscalated`, with no attempt to "resolve" it independently.
3. A human with authority over both offices (the owner, or a shared manager in a corporate scenario) receives the full context of the conflict and decides.
4. After the human's decision, `TowerConflictResolved` records the result in the audit.

**Result:** the Tower never passes its own judgment on "who is right" — it only speeds up technically verifiable cases and documents the rest for a human.

---

## Scenario 4: Normal operation without the Tower, and its return

**Situation:** the Tower is temporarily switched off (planned maintenance).

**What the rest of the ecosystem does:**
1. Each Office automatically switches to P2P fallback (gossip protocol) for critical inter-office needs, or waits in a queue (Queued).
2. No module "breaks" — Archivum Prime, CCA.io, and NexCor continue to work locally with no changes in behavior.
3. When the Tower returns — catch-up sync: a replay of the events accumulated in the queue, with idempotency keys checked to avoid duplicates.
