# Contributor Decision Trees

> **Purpose**: Guide contributors to the right layer and pattern based on their objective.

---

## Layered Architecture

The MSET 01 Client follows a layered architecture with clear separation of concerns.

```
┌─────────────────────────────────────────────────────────────┐
│                       API Layer                             │
│  FeatureAPIRegistryService, SafeService, createKernel()     │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer                         │
│  DomainService, InfraService, GrantAwarePlugin              │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     Domain Layer                            │
│  Session, DomainExtension, Observer, Grant System           │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  Infrastructure Layer                       │
│  Executor, SecretSources, TopologyEmitter, Relay            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   Contracts Layer                           │
│  @mset/types, @mset/grants (shared across all layers)       │
└─────────────────────────────────────────────────────────────┘
```

### Layer Definitions

| Layer | MSET Packages | Responsibility |
|-------|---------------|----------------|
| **API** | `client-phoenix/core/` | Entry points, exposure control, safe/unsafe gating |
| **Application** | `client-phoenix/services/` | Orchestration, workflow composition, no direct I/O |
| **Domain** | `session/`, `grants/` | Business rules, invariants, grant logic |
| **Infrastructure** | `executor/`, `secrets/`, `topology/` | External systems, I/O, network |
| **Contracts** | `types/`, `grants/` | Shared interfaces, DTOs, grant type definitions |

---

## Service Inventory by Layer

### API Layer (`client-phoenix/core/`)

| Component | Type | Purpose |
|-----------|------|---------|
| `FeatureAPIRegistryService` | ChainProjection | Manages safe/unsafe method exposure |
| `SafeService` | ChainProjection | Exposes grant-satisfied methods publicly |
| `UnsafeService` | ChainProjection | Exposes all methods under `.unsafe` |
| `createKernel()` | Factory | Entry point for creating a kernel chain |

### Application Layer (`client-phoenix/services/`)

| Service | Domain | Layer Status | Notes |
|---------|--------|--------------|-------|
| `AuditService` | core | ✅ Correct | Crosscutting, delegates to Core Observer |
| `ClaimService` | core | ✅ Correct | Orchestrates Core claim API |
| `DiagnosticService` | core | ✅ Correct | Error enrichment, introspection |
| `ExecService` | mset:infra | ✅ Correct | Orchestrates Core ExecutorExtension |
| `ExplainService` | core | ✅ Correct | Type introspection |
| `GuardService` | core | ✅ Correct | Runtime grant assertions |
| `LazyService` | core | ✅ Correct | Deferred execution |
| `ModeService` | core | ✅ Correct | Trace/mock/real mode management |
| `NavigationService` | mset:infra | ⚠️ **VIOLATION** | Creates kernels directly with `Object.create` - should use factory |
| `NamespaceService` | mset | ✅ Correct | Namespace management |
| `PlanService` | core | ✅ Correct | Execution plan introspection |
| `ProfileService` | mset | ✅ Correct | Profile container |
| `SecretService` | mset:infra | ✅ Correct | Orchestrates Core SecretsExtension |
| `SessionService` | core | ✅ Correct | Session injection |
| `StrategyService` | core | ✅ Correct | Merge strategy management |
| `ThenableService` | core | ✅ Correct | Thenable chaining |
| `TopologyService` | mset | ⚠️ **VIOLATION** | Contains complex grant-gating logic - should be simpler facade |

### Domain Layer (Core Packages)

| Package | Components | Purpose |
|---------|------------|---------|
| `@mset/session` | Session, DomainExtension, Observer | Core execution environment + extensibility |
| `@mset/grants` | Grant types, Has<>, Gated<>, SplitAPI | Type-safe capability system |
| `@mset/session/ext/` | ClaimExt, ModeExt, NavigationExt, SecretsExt, TopologyExt, ExecutorExt | Domain extensions |

### Infrastructure Layer (Core Packages)

| Package | Components | Purpose |
|---------|------------|---------|
| `@mset/executor` | RealExecutor, TraceExecutor, MockExecutor | Command execution strategies |
| `@mset/secrets` | SecretSourceChain, EnvSecretSource, VaultSecretSource, etc. | Secret resolution backends |
| `@mset/topology` | TopologyGraph, TopologyEmitter | Infrastructure graph management |
| `@mset/relay` | SSH/LXC/Docker relay | Network connectivity |
| `@mset/policy` | PolicyEngine | Runtime policy enforcement |
| `@mset/telemetry` | Telemetry collectors | Observability |

### Contracts Layer

| Package | Components | Purpose |
|---------|------------|---------|
| `@mset/types` | Shared interfaces | Cross-layer type contracts |
| `@mset/grants` (types only) | Grant, SecGrant, CapGrant, TopoGrant | Permission type contracts |

---

## Encapsulation Violations

### ⚠️ NavigationService Violation

**File**: `client-phoenix/src/services/navigation/index.ts`

**Violation**: Creates child kernels directly using `Object.create()` and manual prototype manipulation.

```typescript
// VIOLATION: Application layer creating kernels directly
const newKernel = Object.create(thisKernel) as SessionKernel<NewG>;
(newKernel as any).getSession = () => newChainSession;
```

**Should be**: Use a kernel factory method from the API layer or Core.

**Remediation**:
1. Add `createChildKernel()` factory to kernel-exports.js or session-kernel.ts
2. NavigationService calls factory instead of manual kernel creation

---

### ⚠️ TopologyService Complexity Violation

**File**: `client-phoenix/src/services/topology/index.ts`

**Violation**: Contains complex type-level grant gating logic (`SshResult`, `SecretRequirement`) that should be in Domain layer.

**Should be**: TopologyService should be a thin facade; grant-gating types should be in `@mset/grants` or a Domain-level type helper.

**Remediation**:
1. Move `SecretRequirement<Schema, H>` to `@mset/grants` as a utility type
2. TopologyService imports from grants instead of defining locally

---

## Decision Tree 1: What Layer Should My Code Be In?

```
                    ┌─────────────────────────┐
                    │  What am I building?    │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │  Does it define         │
                    │  entry points?          │
                    └───────────┬─────────────┘
                       YES │         │ NO
                           ▼         ▼
              ┌────────────────┐    ┌─────────────────────────┐
              │   API Layer    │    │  Does it orchestrate    │
              └────────────────┘    │  multiple domains?      │
                                    └───────────┬─────────────┘
                                       YES │         │ NO
                                           ▼         ▼
                          ┌────────────────────┐    ┌─────────────────────────┐
                          │ Application Layer  │    │  Does it define         │
                          └────────────────────┘    │  business rules?        │
                                                    └───────────┬─────────────┘
                                                       YES │         │ NO
                                                           ▼         ▼
                                          ┌────────────────────┐    ┌─────────────────────────┐
                                          │   Domain Layer     │    │  Does it touch          │
                                          └────────────────────┘    │  external systems?      │
                                                                    └───────────┬─────────────┘
                                                                       YES │         │ NO
                                                                           ▼         ▼
                                                          ┌────────────────────┐    ┌────────────────────┐
                                                          │ Infrastructure     │    │  Contracts Layer   │
                                                          │ Layer              │    │  (shared types)    │
                                                          └────────────────────┘    └────────────────────┘
```

---

## Decision Tree 2: Which Pattern in My Layer?

### API Layer Patterns

| Pattern | When to Use |
|---------|-------------|
| `ChainProjection` | Kernel capability evolution (FeatureAPIRegistry, Safe/Unsafe) |
| Factory function | Entry point creation (createKernel) |

### Application Layer Patterns

| Pattern | When to Use |
|---------|-------------|
| `DomainService<'core', API>` | Foundational services (claim, mode, guard) |
| `DomainService<'mset', API>` | System logic services (topology, profile) |
| `DomainService<'mset:infra', API>` | Infrastructure orchestration (exec, navigation, secret) |
| `GrantAwarePlugin` | Grant-gated feature APIs |

### Domain Layer Patterns

| Pattern | When to Use |
|---------|-------------|
| `DomainExtension` | Intercept fork/secret resolution, add system capabilities |
| `Observer` | Crosscutting (audit, metrics, trace) |
| `Service<API>` | Simple API factory attached to Session |
| Grant types | Define new capability/permission types |

### Infrastructure Layer Patterns

| Pattern | When to Use |
|---------|-------------|
| Executor strategy | Command execution (real, trace, mock) |
| SecretSource | Secret backend (env, vault, satchel) |
| TopologyEmitter | Topology graph source |

---

## Anti-Patterns by Layer

| Layer | ❌ Anti-Pattern | ✅ Correct Approach |
|-------|-----------------|---------------------|
| **API** | Defining business logic | Delegate to Application/Domain |
| **Application** | Creating kernels with `Object.create` | Use factory from API/Core |
| **Application** | Defining grant-gating types | Import from Domain layer |
| **Application** | Calling external systems directly | Delegate to Infrastructure |
| **Domain** | Importing from client-phoenix | Only import from contracts |
| **Infrastructure** | Defining business rules | Only implement interfaces from Domain |

---

## Contributor Workflow by Objective

### "I want to add a new CLI command integration"

1. **Layer**: Application (InfraService)
2. **Pattern**: `DomainService<'mset:infra', MyAPI>`
3. **Delegates to**: Core ExecutorExtension
4. **Location**: `packages/client/client-phoenix/src/services/mycli/`

### "I want to add a new secret backend (e.g., AWS Secrets Manager)"

1. **Layer**: Infrastructure
2. **Pattern**: Implement `ISecretSource` interface
3. **Location**: `packages/core/secrets/src/sources/aws.ts`
4. **Register**: Add to SecretSourceChain in consumer code

### "I want to add RBAC/authorization"

1. **Layer**: Domain (DomainExtension + Observer)
2. **Pattern**: `DomainExtension.beforeUse()` for gating
3. **Observer** for audit trail
4. **Location**: `packages/core/session/src/ext/rbac/`

### "I want to add a new kernel capability"

1. **Layer**: API (ChainProjection)
2. **Pattern**: `ChainProjection<InputKernel, OutputKernel>`
3. **Only if**: Adding fundamental kernel evolution (not just API methods)
4. **Location**: `packages/client/client-phoenix/src/core/`

### "I want to add a new grant type"

1. **Layer**: Contracts (grants package)
2. **Pattern**: Add to `@mset/grants` package
3. **Location**: `packages/core/grants/src/`
4. **Update**: Add type helpers (is*, create*)

---

## Pattern Quick Reference

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API Layer                                      │
│  ┌─────────────────┐  ┌─────────────────┐                                   │
│  │ ChainProjection │  │    Factory      │                                   │
│  └─────────────────┘  └─────────────────┘                                   │
└─────────────────────────────────────────────┬───────────────────────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Application Layer                                  │
│  ┌─────────────────┐  ┌─────────────────┐                                   │
│  │  DomainService  │  │GrantAwarePlugin │                                   │
│  └────────┬────────┘  └────────┬────────┘                                   │
└───────────┼────────────────────┼────────────────────────────────────────────┘
            │                    │
            ▼                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Domain Layer                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ DomainExtension │  │    Observer     │  │    Service      │              │
│  └────────┬────────┘  └─────────────────┘  └─────────────────┘              │
└───────────┼─────────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Infrastructure Layer                                │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │    Executor     │  │  SecretSource   │  │ TopologyEmitter │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Extensibility Model: The Socket Pattern

The MSET architecture follows the **Open/Closed Principle** through TypeScript module augmentation. The `@mset/types` package defines "sockets" - empty interfaces that plugins extend without modifying core code.

### How It Works

```typescript
// @mset/types defines the socket (extension point)
export interface NodeTypes {
    host: {};
    local: {};
}
export type NodeType = keyof NodeTypes;  // Union of all keys

// A plugin augments the interface (no core changes)
declare module '@mset/types' {
    interface NodeTypes {
        'wasm-sandbox': { moduleUrl: string };
    }
}

// Now NodeType = 'host' | 'local' | 'wasm-sandbox'
```

### Available Extension Sockets

| Socket | Location | What It Extends |
|--------|----------|-----------------|
| `NodeTypes` | `@mset/types` | Infrastructure node types (host, container, pod) |
| `ConnectionMethods` | `@mset/types` | How to connect between nodes (ssh, docker, lxc) |
| `NetworkTypes` | `@mset/types` | Network topologies (lan, vpn, wireguard) |
| `NetworkCapabilityRegistry` | `@mset/types` | Capabilities per network type |
| `ExecutionModes` | `@mset/types` | Command execution modes (real, trace, mock) |
| `AuditEvents` | `@mset/types` | Observable events for audit trail |
| `StateRegistry` | `@mset/types` | Pipeline state keys |
| `GrantTypes` | `@mset/types` | Grant categories |

### Example: Adding WireGuard VPN Support

```typescript
// File: @mset/provider-wireguard/src/types.ts
declare module '@mset/types' {
    // 1. Add node type for WireGuard peers
    interface NodeTypes {
        'wg-peer': { publicKey: string; allowedIps: string[] };
    }
    
    // 2. Add connection method
    interface ConnectionMethods {
        'wg': { interface: string; endpoint?: string };
    }
    
    // 3. Add network type
    interface NetworkTypes {
        'wireguard': { interface: string };
    }
    
    // 4. Define capabilities for the network
    interface NetworkCapabilityRegistry {
        'wireguard': {
            directSSH: true;
            directTCP: true;
            reliableTransfer: true;
            latency: 'low';
        };
    }
}
```

### Liskov Substitution Compliance

All implementations must satisfy the contracts defined by core interfaces:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Core Contracts (Domain Layer)                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │   IExecutor     │  │  ISecretSource  │  │ DomainExtension │              │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘              │
└───────────┼────────────────────┼────────────────────┼────────────────────────┘
            │                    │                    │
            ▼                    ▼                    ▼
┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐
│  RealExecutor     │  │  EnvSecretSource  │  │ TopologyExtension │
│  TraceExecutor    │  │  VaultSource      │  │ NavigationExt     │
│  MockExecutor     │  │  SatchelSource    │  │ SecretsExtension  │
│  (+ your plugin)  │  │  (+ your plugin)  │  │ (+ your plugin)   │
└───────────────────┘  └───────────────────┘  └───────────────────┘
```

Any new executor, secret source, or extension must implement the same interface. Core code never needs to know about your plugin.

---

## Decision Tree 3: How Do I Add a New Capability?

```
                    ┌─────────────────────────┐
                    │  What am I adding?      │
                    └───────────┬─────────────┘
                                │
            ┌───────────────────┼───────────────────┐
            ▼                   ▼                   ▼
   ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
   │ New node type  │  │ New connection │  │ New network    │
   │ (wasm, lambda) │  │ method (grpc)  │  │ type (wg, zt)  │
   └───────┬────────┘  └───────┬────────┘  └───────┬────────┘
           │                   │                   │
           ▼                   ▼                   ▼
   Augment NodeTypes   Augment Connection-   Augment NetworkTypes
   in @mset/types      Methods in @mset/     + NetworkCapability-
                       types                 Registry

            ┌───────────────────┼───────────────────┐
            ▼                   ▼                   ▼
   ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
   │ New executor   │  │ New secret     │  │ New observer   │
   │ (benchmark)    │  │ backend (aws)  │  │ (metrics)      │
   └───────┬────────┘  └───────┬────────┘  └───────┬────────┘
           │                   │                   │
           ▼                   ▼                   ▼
   Implement IExecutor  Implement ISecret-  Implement Observer
   Register in chain    Source              Register with ctx
```

---

## Extensibility Anti-Patterns

> [!CAUTION]
> These patterns violate Open/Closed and cause maintenance burden.

### ❌ Hardcoded Union Types

**Problem**: Adding a new case requires modifying core code.

```typescript
// BAD: Closed for extension
export type NavigationProtocol = 'ssh' | 'pct' | 'docker' | 'local';

// Adding WireGuard requires editing this file!
export type NavigationProtocol = 'ssh' | 'pct' | 'docker' | 'local' | 'wg';
```

**Solution**: Use the registry pattern.

```typescript
// GOOD: Open for extension via module augmentation
export interface NavigationProtocols {
    ssh: {};
    pct: {};
    docker: {};
    local: {};
}
export type NavigationProtocol = keyof NavigationProtocols;

// Plugin augments without touching core
declare module '@mset/session' {
    interface NavigationProtocols {
        wg: { interface: string };
    }
}
```

### ❌ Switch Statements on Type Discriminators

**Problem**: Every new type requires modifying the switch.

```typescript
// BAD: Closed for extension
function inferPlatform(type: NodeType): string {
    switch (type) {
        case 'host': return 'linux';
        case 'docker': return 'linux';
        case 'lxc': return 'linux';
        // Must add case for every new type!
    }
}
```

**Solution**: Use a pluggable strategy or registry.

```typescript
// GOOD: Register handlers per type
const platformInferrers: Record<NodeType, () => string> = {};

export function registerPlatformInferrer(type: NodeType, fn: () => string) {
    platformInferrers[type] = fn;
}

function inferPlatform(type: NodeType): string {
    return platformInferrers[type]?.() ?? 'unknown';
}
```

### ❌ God Classes with Mixed Concerns

**Problem**: Single class handles multiple unrelated capabilities.

```typescript
// BAD: Violates SRP and OCP
class TopologyManager {
    ssh() { /* ... */ }
    docker() { /* ... */ }
    lxc() { /* ... */ }
    wireguard() { /* ... */ }  // Growing forever!
}
```

**Solution**: Composition over inheritance.

```typescript
// GOOD: Pluggable handlers
interface NavigationHandler {
    supports(method: ConnectionMethod): boolean;
    navigate(target: string, params: EdgeParams): Promise<Session>;
}

class NavigationRegistry {
    private handlers: NavigationHandler[] = [];
    register(handler: NavigationHandler) { this.handlers.push(handler); }
}
```

---

## Extensibility Checklist

When adding new capabilities, verify:

- [ ] **No core code modified** - Only augmented types or new files
- [ ] **Implements existing interface** - IExecutor, ISecretSource, DomainExtension, Observer
- [ ] **Uses registry pattern for types** - Not hardcoded unions
- [ ] **Pluggable strategy** - Not switch statements on type discriminators
- [ ] **Consumer-side registration** - Plugin is registered by consuming code, not auto-loaded

---

## Concept Independence: Navigation vs Topology

> [!IMPORTANT]
> Navigation and Topology are **independent concepts** that MSET joins for convenience. Third-party extensions can use one without the other.

### The Two Concepts

| Concept | Definition | Can Exist Alone? |
|---------|------------|------------------|
| **Navigation** | "Change execution context to location X" | ✅ Yes - just adds TopoGrant |
| **Topology** | "Graph of how nodes connect" | ✅ Yes - just data structure |

### How They're Joined in MSET

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Core Layer: Independent                                                    │
│  NavigationExtension (no graph) ←→ TopologyExtension (requires graph)       │
│  Both implement onSpawnRequest() - first to handle wins                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  MSET Domain Layer: Joined for Convenience                                  │
│  TopologyService = Navigation + Topology + Secrets                          │
│  Provides: compile-time host validation, secret-gated SSH, smart paths      │
└─────────────────────────────────────────────────────────────────────────────┘
```

### When to Keep Concepts Separate

Ask: "Should a third-party be able to use concept A without concept B?"

- **Yes** → Keep loosely coupled via shared sockets
- **No** → Can merge, but document the coupling

---

## Unwired vs Vestigial Code

> [!WARNING]
> Before deleting "unused" code, determine if it's truly vestigial or just unwired.

| Term | Meaning | Action |
|------|---------|--------|
| **Vestigial** | Served past purpose, no longer needed | Delete |
| **Unwired** | Valid abstraction not connected | Complete the wiring |
| **Placeholder** | Intentionally empty for future | Document as TODO |

### Detection Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Is this code unused (underscore prefix, no callers)?                      │
└──────────────────────────────────┬─────────────────────────────────────────┘
                                   │ YES
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Does the abstraction represent a valid use case?                          │
│  (e.g., "navigation without topology graph")                               │
└──────────────────────────────────┬─────────────────────────────────────────┘
                   NO │                        │ YES
                      ▼                        ▼
           ┌────────────────────┐   ┌────────────────────────────────────────┐
           │  Safe to delete    │   │  Don't delete - wire up the            │
           │  (truly vestigial) │   │  abstraction or document as TODO       │
           └────────────────────┘   └────────────────────────────────────────┘
```

### Example: NavigationProtocol

`NavigationProtocol` was initially thought to be vestigial because:
- `_options` prefix indicated unused parameter
- `TopologyExtension` derives method from graph

But it's actually **unwired**, serving:
- Navigation without topology (user specifies protocol explicitly)
- Ad-hoc connections not in the graph
- Third-party extensions not using MSET topology

**See**: [Case Study: NavigationProtocol](./case-study-navigation-protocol.md)


