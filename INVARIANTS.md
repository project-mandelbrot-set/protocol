# MSET Protocol Invariants

> *If your language cannot enforce these properties at compile time, it cannot host MSET.*

---

## Purpose

This document explicitly names which properties define MSET as MSET—independent of any specific implementation. It distinguishes between **essential invariants** (definitionally required) and **implementation details** (incidental to TypeScript or any other host language).

The goal is to preempt category errors: treating MSET as a message protocol that should be "language-agnostic" misunderstands what the protocol fundamentally is.

---

## The Foundational Claim

**MSET is a perspectival protocol.**

The protocol is not expressed *using* types—it is expressed *as* types.

The experience of using MSET is not:
> "The program checks if I have permission"

It is:
> "The world I'm allowed to see has changed"

This is enforced by the type system, not by runtime checks.

---

## Essential Invariants

These properties MUST be enforceable at compile time for a language to host MSET:

### 1. Structural Absence

**Definition:** Unavailable actions do not exist in the interaction surface.

**Requirement:** The type system must be able to *remove* members from a type based on the absence of grants. Not hide them—remove them. The action must be unnamable, unreferenceable, impossible to express.

**What This Means:**
- Methods that require grants you don't have must not appear on the type
- Attempting to call them must be a compile-time error, not a runtime exception
- The developer cannot even write code that attempts the forbidden action

**Why This Matters:**
- Agents cannot hallucinate actions that don't exist in their type context
- "Creative workarounds" are impossible—there's nothing to work around
- Security is structural, not behavioral

### 2. Perspective Narrowing

**Definition:** Adding a grant returns a *new* session with a *different* type that exposes additional capabilities.

**Requirement:** The type system must support type-level transformations where the output type is a function of the input grants.

**What This Means:**
```
Session<{}>             → no methods visible
Session<{SshGrant}>     → ssh() method appears
Session<{SshGrant, AdminGrant}> → ssh() and admin() visible
```

Each grant combination produces a distinct type with a distinct API surface.

**Why This Matters:**
- The session's type IS its capability
- There is no gap between "what you're allowed to do" and "what you can express"

### 3. Compile-Time Capability Gating

**Definition:** The set of available actions is determined at compile time based on the grants present in the session's type.

**Requirement:** The host language must support conditional type membership—the presence or absence of type-level information must control which members exist on a type.

**What This Means:**
- TypeScript: Conditional types + mapped types + template literal types
- Other languages: Must have equivalent mechanisms (e.g., Rust traits with associated types, Haskell type families)
- Dynamic languages: **Cannot satisfy this requirement**

**Why This Matters:**
- Enforcement happens before any code runs
- No runtime overhead for capability checks
- Impossible to "forget" to check permissions

### 4. Session Immutability

**Definition:** Sessions do not mutate. Operations that modify capability return new sessions.

**Requirement:** The type system must track that `session.withGrant(X)` returns a *different* type than the input.

**What This Means:**
```typescript
const s1 = session.start();           // Session<{}>
const s2 = s1.withGrant('ssh');       // Session<{SshGrant}>

// s1 still has type Session<{}>
// s1 cannot call ssh() even after s2 is created
```

**Why This Matters:**
- Enables branching and rollback
- Each session snapshot is auditable
- No race conditions on capability state

### 5. Type Erasure as Capability Collapse

**Definition:** At runtime, the phantom type information may be erased. The enforcement has already happened at compile time.

**Requirement:** The host language must support phantom types—types that exist for compile-time checking but have no runtime representation.

**What This Means:**
- Grants don't need to exist at runtime
- The type checker is the enforcement mechanism
- Runtime is lighter because validation already happened

**Why This Matters:**
- Zero runtime cost for capability enforcement
- Impossible to bypass at runtime—there's nothing to bypass
- The "check" is structural, not procedural

---

## Non-Essential Properties

These are implementation choices in 01-client that are NOT definitionally MSET:

### TypeScript-Specific Affordances
- Template literal types for grant string parsing
- Specific conditional type syntax
- `as const` assertions
- Utility types like `Omit`, `Pick`, etc.

*Other type systems could implement the same invariants with different mechanisms.*

### Fluent API Syntax
- Method chaining style (`.withGrant().ssh().exec()`)
- Builder pattern

*The invariants could be satisfied with different API shapes.*

### Specific Extension Architecture
- The exact middleware pipeline design
- Provider registration mechanisms
- Attachment patterns

*Other implementations might compose differently while preserving the invariants.*

### Executor Implementation Details
- How secrets are resolved internally
- Connection pooling strategies
- Audit log formats

*Domain-specific and replaceable.*

---

## System-Level MSET

### The Insight: Systems Can Host What Languages Cannot

A single language like Python cannot host MSET because it lacks compile-time type enforcement. **But a system can implement MSET without any single language binding it.**

The key realization: **The invariants don't require a language—they require a boundary where structural absence is enforced.**

### Origin as System-Level MSET

Origin implements MSET at the system architecture level:

| Component | Role in MSET |
|-----------|--------------|
| **Git repository** | Source of truth (grant definitions, claims, agent registrations) |
| **Graph interpretation model** | The "type system" (rules for what grants enable what capabilities) |
| **Rendered surface (website/API)** | The "compiled output" (structurally absent for unpermitted actions) |

```
Agent → [queries] → Rendered Surface → [shows only] → What grants permit
                           ↑
                    The "compile time" is HERE
                    (when the surface is generated from repo state)
```

### How The Invariants Are Satisfied

1. **Structural Absence** — The website only renders actions the agent has grants for. Unpermitted actions were never generated into existence.

2. **Perspective Narrowing** — Different agents with different grants see different rendered surfaces. The Git repo is the same; the projection is different.

3. **Compile-Time Gating** — The "compile time" is the moment the system generates the interface from the repository state. Enforcement happens before the agent sees anything.

4. **No Bypass** — An agent querying the rendered surface cannot invoke actions that don't appear. There's no "access denied"—there's "this concept does not exist in your reality."

### The Projective Lens Applied

This is the **projective lens** from THE_OPTICS_OF_MSET applied at the system level:

```
Git Repository State → [Lens: Grant-based filtering] → Agent's Visible Reality
```

The agent is not observing a pre-existing world and being denied access to parts of it. The agent is seeing a **projected reality** that was generated specifically for their grant context.

### Implications

1. **Agents don't need TypeScript** — An agent operating through Origin's rendered surface experiences MSET's guarantees without any language binding.

2. **Reality IS the type system** — When the system architecture enforces structural absence, the "type checking" is happening in the world, not in a compiler.

3. **Multi-component systems can achieve what single languages cannot** — Python can be the query language, HTML can be the display surface, Git can be the source of truth—and the system as a whole implements MSET.

4. **Origin proves the concept** — This is not theoretical. Origin already demonstrates system-level MSET where the rendered surface IS the narrowed reality.

---

## Language Capability Requirements

### Languages That Can Host MSET

| Language | Mechanism | Notes |
|----------|-----------|-------|
| **TypeScript** | Conditional types, mapped types, phantom types | Reference implementation |
| **Rust** | Trait bounds, associated types, zero-sized types | Could work, different ergonomics |
| **Haskell** | Type families, phantom types, GADTs | Natural fit, different audience |
| **Scala 3** | Match types, opaque types, union types | Possible with effort |

### Languages That CANNOT Host MSET

| Language | Missing Capability |
|----------|-------------------|
| **Python** | No compile-time type enforcement, types are advisory |
| **JavaScript** | No type system at compile time |
| **Ruby** | No static types |
| **PHP** | Runtime type checking only |
| **Go** | No generics (until recently), no conditional types |

**This is not a limitation of MSET. It is a feature.**

Languages that cannot enforce perspective at compile time cannot provide the guarantees MSET promises. Attempting to "port" MSET to these languages would produce something that looks like MSET but lacks its core properties.

---

## The Rock/TCP Analogy

TCP does not become "incomplete" because rocks cannot implement it.

Lambda calculus does not become "inaccessible" because BASIC cannot encode it.

Dependent types are not "immature" because Java cannot host them.

**Likewise: MSET does not owe dynamic languages an implementation.**

If anything, this is a feature:
- It draws a hard line around what kinds of reasoning are allowed
- It refuses to collapse safety into convention
- It encodes authority into what *can be thought*, not what *is checked*

---

## Conformance

### Language-Level Conformance

A language implementation conforms to MSET if and only if:

1. **Structural Absence** — Unavailable actions are unnamable at compile time
2. **Perspective Narrowing** — Grants produce distinct types with distinct API surfaces
3. **Compile-Time Gating** — Capability is enforced before runtime
4. **Session Immutability** — Grant operations return new typed sessions
5. **No Bypass** — There is no mechanism to circumvent grant requirements except through explicitly marked escape hatches (`.unsafe`)

If any of these properties can only be enforced at runtime, the implementation is **not MSET**—it is a runtime permission system with MSET-like naming.

### System-Level Conformance

A system architecture conforms to MSET if and only if:

1. **Structural Absence** — The rendered surface contains only actions the grants permit; unpermitted actions are never generated
2. **Perspective Narrowing** — Different grant contexts produce different rendered surfaces from the same source of truth
3. **Boundary Enforcement** — The enforcement happens at the rendering boundary, before the agent sees the surface
4. **Immutable Source** — The source of truth (e.g., Git repo) is append-only and auditable
5. **No Bypass** — An agent cannot invoke an action that doesn't appear in their rendered surface

System-level MSET allows dynamic languages (Python, JavaScript) to be **consumers** of MSET-compliant surfaces, even though they cannot **implement** MSET themselves.

---

## Conclusion

MSET is not a message protocol.  
MSET is not a permission framework.  
MSET is not a runtime access control system.

**MSET is a perspectival capability protocol where structural absence is the enforcement mechanism.**

This can be achieved at two levels:

1. **Language-level** — A type system that removes unavailable actions from the type before the developer can write code (e.g., TypeScript, Rust, Haskell)

2. **System-level** — An architecture that projects capabilities into a rendered surface before the agent can query it (e.g., Origin with Git + interpretation model + rendered website)

Languages that cannot express "this reality does not contain that action" cannot host MSET. But **systems** that enforce structural absence at their boundaries can implement MSET even when composed of languages that individually cannot.

The invariants define what MSET is. The substrate—language or system—is a choice.

---

*This document exists so that future readers do not attempt to smash TCP out of rocks and call it a protocol flaw—but also recognize that TCP can be implemented by many things that are not rocks.*

