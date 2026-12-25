# NeoGenesix NexCor

**The Orchestrated Communication Core of the NeoGenesix ecosystem.**

**Transparent. Auditable. Orchestrated.**

## What it is

NexCor is the communication and trust layer of the NeoGenesix ecosystem: a messenger, an HITL system, the Trust Passport, and an Event Sourcing foundation for all messages between Cabinets, Offices, and the Tower. It is the fourth module on the roadmap — released after CCA.io, Archivum Prime, and Office, building on the already finished memory and archiving infrastructure.

## Key architecture

- **Event Sourcing + CQRS:** a complete history of every message, easy replay of state.
- **HITL (Human-in-the-Loop), 4 levels:** Notification → Approval → Intervention → Escalation, with separate System SLA and Human Response SLA (we do not promise the impossible — a human is always given real time to react).
- **Undo Window:** 30–60 seconds to cancel a confirmed action, depending on the HITL level.
- **Trust Passport:** the reference trust schema for the entire ecosystem (`nexum-protocol/trust_passport.schema.json`) — other modules adapt to it, they do not create their own variants.
- **QC Layer:** MVP mode (single-model self-check) by default; Full mode (multi-model cross-verification) — Phase 2+, not from day one.
- **Graceful Degradation Matrix:** clearly defined behavior when the Secretary, KMS, or other components fail.

## Security

Ed25519 for signatures — fast and compact, **not post-quantum resistant** (like RSA/ECDSA). Crypto-agility is built in for a future replacement with a PQC algorithm without rewriting the Trust Passport schema.

## Tech stack

FastAPI + NATS + Redis + PostgreSQL. The Federation API is protected by mTLS + `office_id` verification.

## Documentation

- [PRD](./PRD.md)
- [Architecture](./ARCHITECTURE.md)
- [Security and GDPR](./SECURITY_GDPR.md)
- [Integration](./INTEGRATION.md)
- [Use case scenarios](./USE_CASE_SCENARIOS.md)

## Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**

## License

MIT
