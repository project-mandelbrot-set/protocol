# Case Study: Fork Ergonomics and the Builder Pattern

> **Status**: Design Analysis  
> **Authors**: Collaborative discussion  
> **Date**: 2026-01-25  

## The Question

How should we improve fork ergonomics for both human developers and AI agents while preserving MSET's core principles of:
- **Extensibility** — plugins can add new behaviors
- **Modularity** — components are loosely coupled  
- **Opt-in** — features are optional, not forced

## Initial Approach (Rejected)

### The God Object Anti-Pattern

An initial proposal was to add convenience methods directly to `Session`:

```typescript
interface Session<G extends Grant> {
    // ❌ These EXPAND the core API
    escalate<Add>(claims: ValidatedClaim<Add>[]): Session<G | Add>;
    deescalate<R>(capabilities: R[]): Session<Exclude<G, ...>>;
    sandbox<Only>(claims: ValidatedClaim<Only>[]): Session<Only>;
    spawn(): Session<G>;
    fork(): ForkBuilder<G>;
}
```

### Why This Is Wrong

1. **Core Pollution** — Session becomes a god object with many responsibilities
2. **Violation of Open-Closed** — Adding features requires modifying core
3. **Not Opt-In** — Every consumer sees these methods, even if irrelevant
4. **Harder to Maintain** — Core changes ripple to all consumers

> [!CAUTION]
> Adding "convenience" methods to core types is a common anti-pattern. 
> It trades short-term ergonomics for long-term maintenance burden.

---

## Existing Infrastructure (Often Overlooked)

Before proposing new patterns, we examined what already exists:

### 1. PendingOperation Pattern

```typescript
// Already exists in lazy-service
interface PendingOperation<T> extends PromiseLike<T> {
    readonly kind: string;
    describe(): string;     // Introspect before execution
    execute(): Promise<T>;  // Explicit execution
}
```

This pattern provides:
- **Laziness**: Operations are described, not executed
- **Introspection**: `.describe()` explains what will happen
- **Thenable**: `await` triggers execution seamlessly

### 2. ExecutionPlan Pattern

```typescript
// Already exists - composes multiple pending operations
interface ExecutionPlan extends PendingOperation<unknown[]> {
    readonly operations: readonly PendingOperation<unknown>[];
    validateNotUnsafe(): ValidationResult;
    toAST(): PlanAST;
}
```

### 3. ChainProjection Pattern

```typescript
// Already exists - transforms kernel types
interface ChainProjection<InputKernel, OutputKernel> {
    readonly name: string;
    project(kernel: InputKernel): OutputKernel;
}
```

### 4. Typed Grant Drop

```typescript
// ForkOptions with typed drop support
interface ForkOptions<Add extends Grant, Drop extends Grant = never> {
    add: ValidatedClaim<Add>[];
    drop?: ValidatedClaim<Drop>[];  // Type-safe grant removal!
}
```

> [!IMPORTANT]
> **Grant reduction is type-safe** via the `drop` field.  
> Both additions and removals use `ValidatedClaim` for refactorability.

---

## The Real Problem: Mental Model Clarity

### Typed Drop Makes Intent Clear

```typescript
// Intent is clear: add SSH claim, drop trace from parent
fork({
    add: [sshClaim],
    drop: [traceClaim],  // Typed claim, not a string!
});
```

Both additions and removals use `ValidatedClaim`:
- `add` = grants being added to child
- `drop` = grants NOT inherited from parent
- All grant references are type-safe and refactorable

### What We Actually Want

Clear expression of intent:
- "I'm adding permissions" → escalation
- "I'm removing permissions" → de-escalation  
- "I'm starting fresh" → sandbox
- "I'm building a complex transition" → need to inspect before committing

---

## Correct Approach: Opt-In Helpers

### Principle: Facades, Not Core Extensions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Core Layer (Minimal, Stable)                                               │
│                                                                             │
│  Session.fork(options) — single primitive, takes SpawnOptions              │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Helper Layer (Opt-In, Ergonomic)                                           │
│                                                                             │
│  createPendingFork()   — applies PendingOperation pattern to fork          │
│  forkIntentToOptions() — converts domain intent to SpawnOptions            │
│  Type aliases          — domain-specific names for patterns                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Implementation: PendingFork

```typescript
// packages/core/session/src/helpers/fork-builder.ts

import type { Grant, ValidatedClaim } from '@mset/grants';
import type { Session, SpawnOptions } from '../types.js';

/**
 * ForkIntent - describes session transition intent.
 * 
 * This is the DOMAIN layer concept. Implementation details
 * are hidden behind the typed ValidatedClaim interface.
 */
export interface ForkIntent<Add extends Grant = never> {
    readonly additions: ValidatedClaim<Add>[];
    readonly removals: readonly string[];
    readonly reason?: string;
}

/**
 * PendingFork - a fork that can be inspected before execution.
 * 
 * Implements PendingOperation for consistency with ExecutionPlan.
 */
export interface PendingFork<G extends Grant, Add extends Grant> 
    extends PromiseLike<Session<G | Add>> {
    
    readonly __pending: true;
    readonly kind: 'fork';
    
    /** Describe what this fork will do */
    describe(): string;
    
    /** Execute the fork */
    execute(): Promise<Session<G | Add>>;
    
    /** Add a claim to the fork */
    add<NewGrant extends Grant>(
        claim: ValidatedClaim<NewGrant>
    ): PendingFork<G, Add | NewGrant>;
    
    /** Drop a capability from the child */
    drop(capability: string): PendingFork<G, Add>;
    
    /** Set audit reason */
    because(reason: string): PendingFork<G, Add>;
}
```

### Usage: Clear Intent

```typescript
import { createPendingFork } from '@mset/session/helpers';

// Build the fork - each step is clear
const transition = createPendingFork(session)
    .add(sshClaim)
    .add(secretClaim)
    .drop('mode:real')
    .because('Creating read-only production access');

// Inspect before committing
console.log(transition.describe());
// Output: "Fork (+2 grants, -1 capability): Creating read-only production access"

// Execute
const childSession = await transition;
```

---

## Agent-First Considerations

### Why Introspection Matters

An AI agent needs to:
1. **Explain its actions** before taking them
2. **Validate safety** before execution
3. **Generate programmatic transformations** from plans

The `PendingOperation` pattern enables all three:

```typescript
// Agent can explain its plan
const plan = createPendingFork(session)
    .add(await session.claim(topoGrant('prod-server')))
    .drop('mode:real');

// Agent can describe to user
console.log(`I'm about to: ${plan.describe()}`);

// Agent can validate
if (plan.describe().includes('mode:real')) {
    console.log('Confirmed: removing real execution capability');
}

// Agent can execute when ready
const safeSession = await plan;
```

### Type Aliases for Domain Adaptation

Different domains can name this pattern appropriately:

```typescript
// MSET Infrastructure domain
type SessionTransition<From, To> = PendingFork<From, To>;
type Escalation<G, Add> = PendingFork<G, Add>;
type Sandbox<Only> = PendingFork<never, Only>;

// E-commerce domain (hypothetical)
type CheckoutFlow = PendingFork<CartGrant, OrderGrant>;

// Deployment domain (hypothetical)  
type RolloutPlan = PendingFork<StagingGrant, ProductionGrant>;
```

---

## Key Learnings

### ✅ Correct Patterns

| Pattern | Why It's Correct |
|---------|------------------|
| Helper functions, not core methods | Core stays minimal, helpers are opt-in |
| Reuse PendingOperation | Consistent with existing lazy/plan patterns |
| Type aliases for domains | Domain-specific vocabulary without code duplication |
| `describe()` for introspection | Enables explanation before execution |
| Thenable for seamless await | No special execution API needed |

### ❌ Incorrect Patterns

| Anti-Pattern | Why It's Wrong |
|--------------|----------------|
| Adding methods to Session | Creates god object, violates open-closed |
| New execution primitive | Redundant with existing fork() |
| Builder in core | Should be opt-in helper, not mandatory |
| Strategy without intent | Implementation details shouldn't be API |

### ⚠️ Nuances

| Consideration | Resolution |
|---------------|------------|
| Fork is sync, claim is async | Two-phase pattern: async claim, sync fork |
| Grant removal exists but is hidden | Surface via helpers, not new primitives |
| Extensions need escape hatches | `createValidatedClaim` with `'extension'` source |
| Denial should not be exceptional | Two-phase claim/fork separates concern |

---

## Implementation Checklist

To implement this pattern:

- [ ] Create `packages/core/session/src/helpers/fork-builder.ts`
- [ ] Implement `ForkIntent` interface
- [ ] Implement `PendingFork` interface extending `PendingOperation` pattern
- [ ] Implement `createPendingFork()` factory function
- [ ] Implement `forkIntentToOptions()` for converting to SpawnOptions
- [ ] Export from `@mset/session/helpers` subpath
- [ ] Add type aliases for common patterns
- [ ] Document in contributor guide

---

## Relationship to Other Components

```mermaid
graph TD
    subgraph "Core Layer (Stable)"
        Session["Session.fork(options)"]
        SpawnOptions["SpawnOptions"]
    end
    
    subgraph "Helper Layer (Opt-In)"
        PendingFork["PendingFork"]
        ForkIntent["ForkIntent"]
        Helpers["createPendingFork()"]
    end
    
    subgraph "Domain Layer (Custom)"
        TypeAliases["Type Aliases"]
        DomainServices["Domain Services"]
    end
    
    PendingFork -->|"converts to"| SpawnOptions
    ForkIntent -->|"describes"| PendingFork
    Helpers -->|"creates"| PendingFork
    PendingFork -->|"executes via"| Session
    TypeAliases -->|"alias"| PendingFork
    DomainServices -->|"use"| Helpers
```

---

## Summary

The fork ergonomics discussion revealed a common architectural trap: **mistaking convenience for correctness**. 

Adding methods to core types feels ergonomic but creates maintenance burden. The correct approach is:

1. **Keep core minimal** — `Session.fork(options)` is sufficient
2. **Use existing patterns** — `PendingOperation` already solves lazy introspection
3. **Opt-in helpers** — `createPendingFork()` is imported, not inherited
4. **Domain adaptation** — Type aliases let domains name concepts appropriately

This maintains MSET's principles while improving developer and agent experience.
