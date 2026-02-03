# MSET Protocol Specification

**Version**: 0.1.0-draft  
**Status**: Working Draft  
**Last Updated**: 2026-02-03

---

## Abstract

The MSET Protocol defines a **perspectival capability framework** where unavailable actions are structurally absent rather than runtime-denied. Unlike allowlists (which model what is *permitted*), MSET models what *exists*—the interaction surface itself changes based on current capability.

This specification describes the primitives, patterns, and requirements for conforming implementations. For essential invariants and language requirements, see [INVARIANTS.md](./INVARIANTS.md).

---

## 1. Introduction

### 1.1 Purpose

Traditional capability systems enforce restrictions at runtime:
- An action exists
- The caller attempts the action
- The system checks permission
- The action succeeds or throws an error

MSET inverts this model:
- Only available actions exist
- Unavailable actions are absent from the interaction surface
- There is nothing to attempt, nothing to deny

This is **structural absence**: the shape of the interaction surface reflects current capability.

### 1.2 Scope

This specification defines:
- The primitive types and their semantics
- The patterns implementations must follow
- The requirements for conformance

This specification does not define:
- A specific implementation language
- A specific domain (infrastructure, governance, etc.)
- Wire formats or serialization

### 1.3 Terminology

| Term | Definition |
|------|------------|
| **Session** | A capability envelope that determines what actions are available |
| **Grant** | A capability marker that enables specific actions |
| **Claim** | A request for a grant, subject to validation |
| **Observer** | An entity that validates claims and issues grants |
| **Extension** | Middleware that resolves cross-cutting concerns |
| **Executor** | The component that interfaces with external reality |
| **Structural Absence** | The property that unavailable actions do not exist in the interaction surface |

---

## 2. Primitives

### 2.1 Session

A **Session** is the fundamental unit of interaction in MSET. It carries:

1. **Grants** — The set of capabilities currently held
2. **Context** — Domain-specific state accumulated during the session
3. **Extensions** — Middleware that processes actions

#### 2.1.1 Session Properties

| Property | Type | Description |
|----------|------|-------------|
| `grants` | Set<Grant> | Current capability set |
| `context` | Context | Domain-specific accumulated state |
| `extensions` | List<Extension> | Registered middleware |

#### 2.1.2 Session Operations

| Operation | Signature | Description |
|-----------|-----------|-------------|
| `withGrant` | `(key: GrantKey) → Session` | Returns a new session with the additional grant |
| `withClaim` | `(claim: Claim) → Session \| Rejection` | Submits a claim for validation |
| `invoke` | `(action: Action) → Result` | Executes an action through the resolution pipeline |

#### 2.1.3 Session Immutability

Sessions MUST be immutable. Operations that modify capability (`withGrant`, `withClaim`) return **new** sessions rather than mutating the existing session.

```
session1 = mset.start()           // Session<{}>
session2 = session1.withGrant(A)  // Session<{A}>
session3 = session2.withGrant(B)  // Session<{A, B}>

// session1 still exists with no grants
// session2 still exists with only grant A
```

This enables branching, rollback, and audit trails.

### 2.2 Grant

A **Grant** is a capability marker. Grants are:

1. **Composable** — Multiple grants combine to form capability sets
2. **Typed** — Each grant has a distinct identity
3. **Phantom** — Grants exist in the type system (or equivalent), not necessarily at runtime

#### 2.2.1 Grant Properties

| Property | Type | Description |
|----------|------|-------------|
| `key` | GrantKey | Unique identifier for the grant type |
| `constraints` | Constraints? | Optional limitations on the grant |

#### 2.2.2 Grant Categories

Implementations SHOULD define grants in categories:

| Category | Example Keys | Purpose |
|----------|--------------|---------|
| **Mode** | `mode:trace`, `mode:real`, `mode:mock` | Controls execution level |
| **Capability** | `ssh`, `admin`, `write` | Enables specific actions |
| **Resource** | `node:prod-web`, `secret:api-key` | Access to specific resources |

#### 2.2.3 Default Grants

Implementations MUST define default grants for new sessions. The recommendation:

- **Default**: `mode:trace` — New sessions can observe but not affect
- **Opt-in**: `mode:real` — Must be explicitly claimed to execute

### 2.3 Claim

A **Claim** is a request for a grant. Claims are:

1. **Validatable** — Observers can accept or reject claims
2. **Auditable** — Claim attempts are recorded
3. **Conditional** — May require evidence or context

#### 2.3.1 Claim Properties

| Property | Type | Description |
|----------|------|-------------|
| `grantKey` | GrantKey | The grant being requested |
| `evidence` | Evidence? | Optional proof supporting the claim |
| `context` | Context? | Optional context for the request |

#### 2.3.2 Claim Resolution

```
claim(grantKey, evidence?) 
  → observers.validate(claim)
    → if valid: session.withGrant(grantKey)
    → if invalid: Rejection(reason)
```

### 2.4 Observer

An **Observer** validates claims and issues grants. Observers are:

1. **Composable** — Multiple observers can validate a single claim
2. **Domain-specific** — Different domains have different validation logic
3. **Auditable** — Observer decisions are recorded

#### 2.4.1 Observer Interface

```
interface Observer {
  // Can this observer validate this claim?
  canValidate(claim: Claim): boolean
  
  // Validate the claim
  validate(claim: Claim, session: Session): ValidationResult
}

type ValidationResult = 
  | { valid: true, grant: Grant }
  | { valid: false, reason: Reason }
```

#### 2.4.2 Observer Composition

When multiple observers can validate a claim, implementations MUST define a composition strategy:

- **All** — All observers must approve
- **Any** — At least one observer must approve
- **Quorum** — A threshold of observers must approve

### 2.5 Extension

An **Extension** handles cross-cutting concerns during action resolution. Extensions are:

1. **Ordered** — Execute in registration order
2. **Context-aware** — Can read and modify resolution context
3. **Domain-specific** — Implement domain logic

#### 2.5.1 Extension Interface

```
interface Extension {
  name: string
  
  // Called during action resolution
  resolve?(context: ResolutionContext): ResolutionContext
  
  // Called to validate claims
  validateClaim?(claim: Claim, session: Session): boolean
  
  // Called to provide available actions
  getCapabilities?(session: Session): Capability[]
}
```

#### 2.5.2 Standard Extensions

Implementations SHOULD provide these extensions:

| Extension | Concern |
|-----------|---------|
| **SecretsExtension** | Resolves secrets without exposing values |
| **ModeExtension** | Enforces trace/mock/real execution |
| **ClaimsExtension** | Validates grant requirements |

### 2.6 Executor

The **Executor** interfaces with external reality. Executors are:

1. **Selected dynamically** — Based on session grants and manifest requirements
2. **Isolated** — Execute fully-resolved manifests, no decision-making
3. **Composable** — Multiple executors can be registered

#### 2.6.1 Executor Interface

```
interface Executor {
  // Can this executor handle this manifest?
  canHandle(manifest: ExecutionManifest): boolean
  
  // Execute the manifest
  execute(manifest: ExecutionManifest): ExecutionResult
}
```

#### 2.6.2 Execution Manifest

The manifest is a fully-resolved instruction set:

```
interface ExecutionManifest {
  mode: 'trace' | 'mock' | 'real'
  steps: Step[]
  resolvedSecrets: Map<Key, Value>
  resolvedContext: Context
  claims: ValidatedClaim[]
}
```

The executor does not resolve secrets or validate claims — that was already done during resolution.

---

## 3. Patterns

### 3.1 Structural Absence

**Definition**: Unavailable actions do not exist in the interaction surface.

#### 3.1.1 Requirements

1. Actions lacking required grants MUST NOT appear in the available action set
2. Attempting an unavailable action MUST be a compile-time error or structural impossibility at the projection boundary
3. Runtime permission checks are NOT compliant with structural absence—there is no "access denied," there is "does not exist"

#### 3.1.2 Implementation Levels

**Language-Level Implementation** (01-client, etc.):
- Use conditional types or phantom types to remove methods from the type
- Methods for missing grants should type as `never` or equivalent
- The type system IS the enforcement mechanism

**System-Level Implementation** (Origin, etc.):
- The rendered surface (API, website) contains only what grants permit
- Unpermitted actions are never generated into the surface
- The projection boundary (rendering from source of truth) IS the enforcement mechanism

> [!IMPORTANT]
> Dynamic languages (Python, JavaScript) cannot **host** MSET at the language level because they lack compile-time enforcement. However, agents using dynamic languages can be **consumers** of MSET-compliant surfaces (system-level implementations). See [INVARIANTS.md](./INVARIANTS.md) for details.

### 3.2 Resolution and Collapse

**Definition**: Actions pass through a resolution pipeline before execution.

#### 3.2.1 The Pipeline

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  INVOCATION │ ──▶ │ RESOLUTION  │ ──▶ │  COLLAPSE   │
│  (Intent)   │     │ (Extensions)│     │ (Executor)  │
└─────────────┘     └─────────────┘     └─────────────┘
```

1. **Invocation**: The caller expresses intent
2. **Resolution**: Extensions process the intent, resolving cross-cutting concerns
3. **Collapse**: The executor runs the fully-resolved manifest

#### 3.2.2 Requirements

1. Resolution MUST complete before execution begins
2. Secrets resolved during resolution MUST NOT be returned to the caller
3. The executor receives a manifest, not raw intent

### 3.3 Discovery (The Unsafe Pattern)

**Definition**: A mechanism to discover unavailable actions with guidance.

#### 3.3.1 Requirements

1. Implementations MUST provide a discovery interface
2. The discovery interface shows all possible actions, not just available ones
3. Each unavailable action MUST include guidance on how to obtain it

#### 3.3.2 Naming

The discovery interface SHOULD be named `unsafe` or equivalent:

```
session.ssh(...)         // Only available if SshGrant is held
session.unsafe.ssh(...)  // Always visible, with guidance
```

#### 3.3.3 Guidance Format

```
{
  action: "ssh",
  available: false,
  requiredGrants: ["ssh"],
  missingGrants: ["ssh"],
  guidance: "Add .withGrant('ssh') to your session"
}
```

### 3.4 Mode Elevation

**Definition**: Sessions start in observation mode and must explicitly elevate to execute.

#### 3.4.1 Modes

| Mode | Behavior |
|------|----------|
| **Trace** | Log what would happen, no side effects |
| **Mock** | Return synthetic data, no side effects |
| **Real** | Execute with side effects |

#### 3.4.2 Requirements

1. New sessions MUST default to trace mode
2. Real mode MUST be explicitly claimed
3. Mode grants MUST be auditable

---

## 4. Conformance

### 4.1 Essential Invariants

Conforming implementations MUST satisfy the essential invariants defined in [INVARIANTS.md](./INVARIANTS.md):

1. **Structural Absence** — Unavailable actions are unnamable/unreachable
2. **Perspective Narrowing** — Grants produce distinct interaction surfaces
3. **Boundary Enforcement** — Enforcement at compile-time (language) or projection (system)
4. **Session Immutability** — Grant operations return new sessions
5. **No Bypass** — Except through explicitly marked `.unsafe` escape hatches

### 4.2 Conformance Types

| Type | Description | Example |
|------|-------------|---------|
| **Language-Level** | Type system enforces structural absence at compile time | 01-client (TypeScript) |
| **System-Level** | Architecture enforces structural absence at projection boundary | Origin (Git + rendered surface) |

### 4.3 Conformance Levels

| Level | Requirements |
|-------|--------------|
| **Minimal** | Session, Grant, withGrant, structural absence |
| **Standard** | Minimal + Claim, Observer, Extension, mode elevation |
| **Full** | Standard + Executor, discovery pattern, manifest format |

### 4.4 Conformance Claims

Implementations claiming MSET conformance MUST:

1. State their conformance type (language-level or system-level)
2. State their conformance level (minimal, standard, full)
3. Satisfy all essential invariants from INVARIANTS.md
4. Pass the conformance test suite (when available)

---

## 5. Security Considerations

### 5.1 Secrets

1. Secrets MUST be resolved by extensions, not the caller
2. Resolved secrets MUST NOT be returned to the caller
3. Secrets SHOULD flow through to the executor without intermediate storage

### 5.2 Grants

1. Grant escalation MUST go through the claim/observer mechanism
2. Implementations MUST NOT provide mechanisms to bypass grant requirements
3. The `unsafe` discovery pattern MUST NOT execute unavailable actions

### 5.3 Audit

1. All claim attempts SHOULD be logged
2. All executions SHOULD be logged with their grant context
3. Logs SHOULD be immutable

---

## 6. Extensibility

### 6.1 Domain Extensions

Implementations MAY define domain-specific:

1. Grant types
2. Extensions
3. Executors
4. Context formats

### 6.2 Protocol Extensions

Future versions of this specification MAY add:

1. New primitives
2. New patterns
3. Wire formats for interoperability

---

## Appendix A: Example (Pseudocode)

```
// Create a session with infrastructure domain
session = mset()
  .withProfile("infrastructure")
  .start()

// Session has only trace mode by default
// session.type = Session<TraceGrant>

// Add capability grants
session2 = session
  .withGrant("ssh")
  .withGrant("mode:real")

// session2.type = Session<TraceGrant | SshGrant | RealGrant>

// Now SSH is available
result = session2.ssh("prod-server").exec("uptime")

// What happened:
// 1. Invocation: ssh("prod-server").exec("uptime")
// 2. Resolution: 
//    - SecretsExtension fetched SSH key
//    - TopologyExtension calculated path
//    - ModeExtension confirmed real mode
// 3. Collapse:
//    - SshExecutor ran the command
// 4. Result returned
```

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| Action | A callable operation on a session |
| Capability | The ability to perform an action |
| Collapse | The final phase where the executor runs the manifest |
| Context | Domain-specific state accumulated in a session |
| Discovery | The mechanism to explore unavailable actions |
| Evidence | Proof supporting a claim |
| Extension | Middleware that processes actions during resolution |
| Grant | A capability marker that enables actions |
| Manifest | Fully-resolved instruction set for an executor |
| Observer | Entity that validates claims and issues grants |
| Resolution | The phase where extensions process intent |
| Session | Capability envelope determining available actions |
| Structural Absence | The property that unavailable actions don't exist |

---

*This is a living document. Submit issues and proposals to the MSET repository.*
