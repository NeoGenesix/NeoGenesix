NeoGenesix Tower — Integration with the NeoGenesix ecosystem


## 1. The Tower and NexCor — HITL delegation

The Tower **has no HITL channel of its own.** All escalations to a human (policy proposal, conflict escalation, skill approval) are generated through the **NexCor HITL Engine** — the single point of contact with the human for the entire ecosystem. This prevents duplication and inconsistency in how different modules "ask" the human.

## 2. The Tower and Archivum Prime — Skill Hunter

Skill Hunter (an Archivum Prime cabinet) turns to the Tower for searching for and verifying external tools in system mode. A verified skill is returned with a Trust Passport, `issuer.host_office: "tower"`, and is registered in Archivum Prime's shared library.

## 3. The Tower and Office — Policy proposal

When an office's Constitution does not define a particular parameter (for example, a risk threshold), the Tower publishes a proposed default. The Office receives this proposal through a `TowerPolicyProposed` event, but applies it only after HITL confirmation by the owner — the Tower never changes the Constitution directly.

## 4. The Tower and CCA.io/Mini-CCA.io

There is no direct interaction for ordinary working memory (the local-first principle). The Tower participates only when CCA.io K/P1 records take part in federated exchange — and then the same notarial principle applies as for the rest of the ecosystem.

## 5. Federation event flow (end-to-end example)

```
1. Office A: a cabinet generates an event → Mini-Chronicler publishes it in Archivum Prime
2. Archivum Prime: the event is marked as inter_office → routing through the Tower
3. Tower: TowerRelayProcessed — certifies the content_hash, does not see the decrypted contents
4. Office B: receives the message; the Trust Passport confirms its origin
5. If there is a conflict (for example, contradictory Trust Passports) → TowerConflictEscalated
6. A human (the owner of both offices involved) decides → TowerConflictResolved (a record of the result)
```

## 6. Federation registry — the Tower as source of truth

The Tower is the source of truth for the federation contact book (A-6). NexCor Messenger displays this registry as a read cache and does not maintain its own parallel version — avoiding desynchronization.

## 7. API contract (in brief)

- `/federation/relay`, `/federation/incoming` — inter-office routing (mTLS + `office_id`).
- `/federation/peers` — the federation registry (source of truth).
- `/federation/conflicts` — active escalations (not "Tower decisions", but a list of open questions for a human).

The full specification inherits the NexCor §15.5 endpoints as the reference integration contract.
