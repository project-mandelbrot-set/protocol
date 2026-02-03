# MSET Protocol

> *"You only see what you can do."*

The MSET Protocol defines a language-agnostic, domain-agnostic framework for **capability-gated interaction**. It provides primitives and patterns that make the wrong path structurally unavailable, not just forbidden.

---

## What MSET Is

MSET is a **protocol**, not a library. It defines:

1. **Primitives** — Session, Grant, Claim, Observer, Executor
2. **Patterns** — Structural Absence, Resolution/Collapse, Discovery
3. **Values** — The principles that govern MSET implementations

Any language can implement MSET. Any domain can be modeled using MSET.

---

## Documents

| Document | Purpose |
|----------|---------|
| [SPECIFICATION.md](./SPECIFICATION.md) | The formal protocol specification — primitives, patterns, requirements |
| [PHILOSOPHY.md](./PHILOSOPHY.md) | The mental model and design thinking — why MSET works the way it does |
| [INVARIANTS.md](./INVARIANTS.md) | **Essential properties** — what a language must support to host MSET |
| [sources/](./sources/INDEX.md) | **Primary sources** — Transcripts, philosophical roots, and technical foundations for self-correction |

---

## Known Implementations

| Name | Domain | Language | Status |
|------|--------|----------|--------|
| [MSET Origin](../origin/) | Agent Coordination | Protocol-native | Active |
| [MSET 01 Client](../01-client/) | Infrastructure Orchestration | TypeScript | Active |

---

## Quick Start

If you want to **understand** MSET, read [PHILOSOPHY.md](./PHILOSOPHY.md).

If you want to **implement** MSET, read [SPECIFICATION.md](./SPECIFICATION.md).

If you want to **use** an existing implementation, see the implementations above.

---

*The protocol is the substrate. Implementations are projections.*
