# NeoGenesix Tower

**Global orchestration of the NeoGenesix federation. The last, fifth module.**

## What it is

The Tower is not a government and not a judge of the federation, but a **notary**: it certifies the authenticity of inter-office events, coordinates routing, and escalates disputed questions to a human. Every module of the ecosystem is fully operational without the Tower — this is Principle No. 1, from which the entire architecture follows.

**A switched-off Tower = the federation degrades to a set of autonomous modules. This is a normal operating mode, not an emergency** (confirmed by the Graceful Degradation Matrix in NexCor §8: Federation → P2P fallback → Queued).

## Key principle

The Tower **CAN:** certify, log, route, escalate to a human.
The Tower **CANNOT:** override an office's Constitution, decide on the merits in place of a human, read the contents of other people's messages (zero-knowledge relay).

## Structure

The Tower is built on the same pattern as the rest of the ecosystem — an office with its own Constitution (immutable + variable parts), a Secretary, and cabinet-contracts.

## Key functions

- **Inter-office router:** Office → Tower → Office with notarization.
- **Policy proposal (not distributor):** proposes defaults only where an office's Constitution is silent; application is only through HITL confirmation.
- **Skill provider:** serves Skill Hunter requests from Archivum Prime.
- **Escalation to a human:** generates HITL requests through the NexCor HITL Engine — not through its own channel.
- **Certificate Authority:** issues/revokes mTLS certificates for offices (or delegates to an external CA).
- **Zero-knowledge relay:** processes encrypted messages without access to the decryption keys (DEKs).

## Technical compatibility with NexCor

The Tower is reference-compatible with NexCor v2.3: Trust Passport v2.2 format, Event Sourcing, idempotency keys + vector clocks, WireGuard + TLS 1.3 for transport.

## Resource budget

Core ≤ 500MB RAM under a load of 7 offices.

## Documentation

- [PRD](PRD.md)
- [Architecture](ARCHITECTURE.md)
- [Security and GDPR/EU AI Act](SECURITY_GDPR.md)
- [Integration](INTEGRATION.md)
- [Use case scenarios](USE_CASE_SCENARIOS.md)

## Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**

## License

MIT
