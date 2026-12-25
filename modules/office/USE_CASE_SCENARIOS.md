NeoGenesix Office — Use case scenarios


## Scenario 1: A cabinet fulfills its contract with an interchangeable executor

**Situation:** the "Analyst" cabinet is configured with a contract (Goal: market data analysis, Input: a CSV with prices, Output: a JSON report, Skills: pandas analysis). At first the executor is Claude; later the owner decides to try a local model.

**What the Office does:**
1. The Secretary routes the incoming CSV data to the "Analyst" cabinet according to the contract.
2. The contract does not change when the executor is replaced — Input/Output/Skills remain the same.
3. The new execution is logged via Mini-Chronicler and published to Archivum Prime for quality comparison between executors (a Kt Accuracy Score for each).

**Result:** changing the model does not require rewriting the cabinet contract — only replacing the executor.

---

## Scenario 2: HITL escalation on file system access

**Situation:** a cabinet tries to read a local file outside its standard context.

**What the Office does:**
1. The Secretary-Border Guard intercepts the file access request.
2. Since this is a new, unforeseen action, HITL is triggered (the level depends on the risk score; see NexCor Reconciliation §6.2 — "automatic trust").
3. The owner confirms or rejects the access through a contextual chat window.
4. The decision is logged (Mini-Chronicler → Archivum Prime) regardless of the outcome.

**Result:** no cabinet gets silent access to the file system without the owner's explicit control.

---

## Scenario 3: The Office works fully offline (without the Tower)

**Situation:** the Office is deployed on a personal laptop with no connection to the federation.

**What the Office does:**
1. The Secretary works in a purely autonomous mode — the Federation module (`[DRAFT]`) simply does not activate.
2. Mini-CCA.io functions locally, with no dependency on an external CCA.io API.
3. Mini-Chronicler buffers events locally; publication to Archivum Prime happens when a connection appears (or it also works locally if Archivum Prime is deployed on the same device).
4. Skill Hunter switches to autonomous mode — requests for new tools go directly to the owner via chat, not through the Tower.

**Result:** full functionality without the internet or the federation — consistent with the "autonomy by default" principle.

---

## Scenario 4: A hallucination detected through the QC Layer

**Situation:** a cabinet generates a conclusion with a factual error (for example, a wrong date or figure).

**What the Office does:**
1. The QC Layer (cross-model verification) compares the conclusion against an independent check by a second model.
2. The discrepancy is marked in the Trust Passport (low `confidence`, `qc_status: flagged`).
3. Depending on criticality, either an HITL escalation is triggered or the conclusion is published with an explicit low-trust warning.
4. The event is logged as a "detected hallucination" in the statistics the owner will later see in the Cabinet Chronicle (Archivum Prime).

**Result:** the system does not hide its own errors — on the contrary, the "hallucinations detected" metric exists precisely so that they are visible rather than unnoticed.
