NeoGenesix Office — Security and GDPR compliance


## 1. Transport and infrastructure security

Inherited from the common NeoGenesix standard: mTLS for federation requests (`office_id` + certificate), encryption at rest for the Mini-CCA.io storage, an access audit log, and basic RBAC (office owner / cabinet agent / external federated request).

**Specific to the Office:** access to the local file system through the Secretary-Border Guard requires the owner's explicit HITL confirmation — this is not an optional but a mandatory control point (Level 1, Constitution).

## 2. GDPR — division of responsibility between the Office and Archivum Prime

The Office **does not store** long-term personal data — Mini-CCA.io is working memory with Lifeforce decay (just like the standalone CCA.io), and Mini-Chronicler keeps no archive of its own. This means:

- **The right to erasure, to be forgotten, and to data portability** is implemented primarily at the level of Archivum Prime (where Mini-Chronicler publishes events) and CCA.io/Mini-CCA.io (where the standard Lifeforce decay applies).
- **The Office is responsible only for:** the data in the Mini-Chronicler buffer (short-term, until publication) and for its part of Mini-CCA.io (the same logic as in the standalone CCA.io SECURITY_GDPR.md).

## 3. Telegram and other external channels

HITL adapters (for example, `telegram.py`) are notification channels that can transmit fragments of content beyond the local Office. **Requirement:** any external HITL channel must be explicitly marked in the Constitution as a "trusted perimeter", with a description of which types of data may be sent through it (for example, only request metadata, not the full content of personal data).

## 4. Federation API auth (inherited from the NexCor Reconciliation)

`federation/client.py` and `server.py` use the same requirement as NexCor: an mTLS certificate + `office_id` verification. No external Office can send requests on behalf of someone else's `office_id` without the corresponding certificate.

## 5. Backlog

- A DPIA for Offices that process B2B client data (not for personal use).
- Formalization of the "trusted perimeter" for HITL adapters as part of `nexum-protocol`.
