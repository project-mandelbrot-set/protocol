# Master Design Corpus: MSET 01 Client Architecture

> **Status**: Living Document (Replaces `research_summary.md`)
> **Purpose**: Definitive source of truth for the MSET 01 Client architecture, explicitly distinguishing between the Legacy Paradigm (God Class) and the Modern Paradigm (Phoenix/Frozen Kernel).

---

## 1. The Core Foundation (`@mset/core`)
*The stable, type-safe bedrock upon which all paradigms are built.*

The core layer provides the primitives for the "Type-State" architecture. It is **paradigm-agnostic**.

### 1.1 The Session (`Session<G>`)
The `Session` is the execution environment. It is the "node" in the infrastructure graph.
- **Definition**: `packages/core/session/src/types.ts`
- **Key Responsibilities**:
    - **Grant Container**: Holds the immutable set of `Grant` types (`G`).
    - **Extension Host**: Manages `DomainExtension` instances (interceptors).
    - **Visitor Host**: Manages `SessionVisitor` instances (observers).
    - **Secret Resolution**: Resolves secrets via `getSecret<K>(key)`.

### 1.2 The Grant System (`@mset/grants`)
Grants are phantom types that track capabilities, secrets, and state at compile-time. They are not runtime objects but type markers.

| Grant Type | Description | Example |
| :--- | :--- | :--- |
| **`CapGrant<C>`** | Capability | `CapGrant<'execute'>`, `CapGrant<'trace'>` |
| **`SecGrant<K>`** | Secret Access | `SecGrant<'SSH_KEY'>` |
| **`TopoGrant<T>`** | Topology Location | `TopoGrant<'prod-web-1'>` |
| **`NetGrant<N>`** | Network Reachability | `NetGrant<'direct-ssh'>` |
| **`PlatGrant<P>`** | Platform Identity | `PlatGrant<'linux'>`, `PlatGrant<'windows'>` |
| **`StateGrant<K>`** | Captured Evidence | `StateGrant<'tailscale:status'>` |
| **`ResourceGrant<R>`** | Held Resources | `ResourceGrant<'ssh-connection'>` |
| **`EnvGrant<E>`** | Deployment Environment | `EnvGrant<'production'>` |

### 1.3 Extensibility Primitives (The "Module" Layer)
- **`DomainExtension`**: The mechanism for adding *fundamental system capabilities*.
    - **Role**: Encapsulates complex logic (Topology routing, Secret fetching) so the Client doesn't have to.
    - **Nuance**: The "Domain" implies it handles a specific domain of concerns (e.g., `Navigation`, `Secrets`, `Policy`) within the Core.
    - **Candidate for Rename**: This is the component likely intended to be renamed to **`Module`**.

---

## 2. The Legacy Paradigm ("The God Class")
*⚠️ DEPRECATED: Do not use for new development.*

The legacy paradigm attempted to wrap the Core in a single, massive fluent builder.

### 2.1 `FluentChainBuilder`
- **Pattern**: A monolithic class that accumulated methods for every possible operation (`ssh`, `exec`, `docker`, `vault`).
- **Failure Mode**: Became a "God Object" with thousands of lines of code, making it impossible to maintain or tree-shake.
- **State Management**: Mixed mutable state with type accumulation, leading to fragile "magic".

### 2.2 Provider-Level Gating (`defineProvider`)
- **Pattern**: Providers declared requirements at the **module level**.
    ```typescript
    // LEGACY: Provider-level requirement
    defineProvider('my-provider')
      .requires(capGrant('execute')) // <-- Checked at attachment time
      .build();
    ```
- **Flaw**: If a session lacked the grant, the *entire provider* failed to attach, or worse, attached but threw runtime errors. It lacked granularity.

---

## 3. The Modern Paradigm ("Phoenix")
*✅ CURRENT: The standard for all new development.*

The Phoenix architecture inverts the legacy model: the Kernel is empty, and functionality is composed via Services.

### 3.1 The Frozen Kernel (`SealedKernel` / `SessionKernel`)
- **Philosophy**: "The kernel does zero work."
- **Size Limit**: <200 lines.
- **Mechanisms**:
    -   **`Plugin`**: Adds API methods (for infrastructure integrations).
    -   **`ChainProjection`**: Transforms the kernel's type (for core evolution).
- **Responsibilities**:
    -   **State Container**: Holds `KernelMeta` (History) and `IChainSession` (Session Wrapper).
    -   **Composition**: Exposes `.use()` to attach Plugins and `.evolve()` to apply Projections.
    
> **✅ Resolved Debt**: The previously overloaded `.use()` method has been split into:
> - `.use(Plugin)`: **Horizontal Composition**. Adds methods to the current kernel type. Returns `Kernel & API`.
> - `.evolve(Projection)`: **Vertical Evolution**. Transforms the kernel type itself (e.g., wrapping in a proxy, changing the state container). Returns `ProjectedKernel`.
> This distinction enforces type safety: Projections cannot be used with `.use()`, preventing runtime errors where the kernel chain is broken.

### 3.2 Service-First Architecture
Everything is a **Service** (implemented as a `Plugin` or `DomainService`).

#### 3.2.1 Plugin vs. DomainService
-   **`Plugin<K, API>`**: The raw interface for adding methods to a kernel.
-   **`DomainService<D, API>`**: A `Plugin` *with metadata* (`domain`, `name`) for discoverability and consumer isolation.
    -   **Semantic Difference**: While structurally similar, a `DomainService` declares its *intent* and *audience*. Plugins are mechanisms; Domains are boundaries.

#### 3.2.2 The Domain Ethos
-   **`CoreService` ('core')**: **Foundational Primitives**.
    -   *Ethos*: "Mechanics of the system." Agnostic to business logic or infrastructure.
    -   *Use when*: Building cross-cutting concerns like Claims, Mode, Guard, Lazy.
-   **`MsetService` ('mset')**: **System Logic**.
    -   *Ethos*: "The rules of our specific application."
    -   *Use when*: Implementing business logic like Topology management or Policy enforcement.
-   **`InfraService` ('mset:infra')**: **External World Interaction**.
    -   *Ethos*: "Touching the metal."
    -   *Use when*: wrapping external tools (SSH, Docker, K8s).

> **User Ethos**: *"I want to make it 'feel wrong' to try to recreate the god object paradigm... in order for the dev to do anything meaningful they must use a provider."*

### 3.3 Method-Level Gating (`SplitAPI`)
- **Pattern**: Methods are gated individually at compile-time.
    ```typescript
    // MODERN: Method-level gating
    interface ExecAPI<G extends Grant> {
      // Visible only if G has 'mode:real'
      execReal: Gated<G, CapGrant<'mode:real'>, (cmd: string) => Promise<Result>>;
    }
    ```
- **SplitAPI Type Definition**:
    ```typescript
    type SplitAPI<API, Original, G> = 
        SatisfiedAPI<API, G> & { readonly unsafe: UnsatisfiedAPI<API, Original, G> };
    ```
- **Benefit**: Granular control. You can use a provider with partial grants.

---

## 4. Isolation Boundaries & Separation of Concerns

The architecture enforces 6 critical isolation boundaries to ensure security, testability, and auditability.

### 4.1 Client vs. Core (Orchestration vs. Complexity)
- **Client Layer (`@mset/client-phoenix`)**:
    -   **Role**: **High-Level Orchestration**.
    -   **Responsibility**: Expresses intent (e.g., "Navigate to Host") and manages the fluent chain state.
    -   **Example**: `NavigationService.ssh(host)` orchestrates the transition. It calls the Core to perform the complex fork, then wraps the result in a new `SessionKernel` to maintain the fluent API.
- **Core Layer (`@mset/core`)**:
    -   **Role**: **Complexity Encapsulation**.
    -   **Responsibility**: Handles the "how".
    -   **Example**: `NavigationExtension` encapsulates the complexity of resolving the topology graph, handling network traversal (VPNs, Docker bridges), and enforcing edge constraints. It isolates the Client from the details of *how* to reach the host.

### 4.2 Plan vs. Execution (`LazyService`)
- **Boundary**: Separates the *intent* to execute from the *act* of execution.
- **Mechanism**: `LazyService` creates `PendingExec` objects.
- **Benefit**: Allows inspection, validation, and modification of a plan before it touches any infrastructure.
    ```typescript
    const pending = kernel.lazyExec('rm -rf /'); // Safe!
    console.log(pending.describe()); // Inspect before running
    ```

### 4.3 Context Isolation (Immutable Forking)
- **Boundary**: Every state change (navigation, grant claim) creates a *new* Session.
- **Mechanism**: `session.fork()` returns a new instance; the parent remains untouched.
- **Benefit**: Prevents side-effect pollution. You can have multiple branches of execution from the same root.

### 4.4 Environment Isolation (`secureEnv`)
- **Boundary**: The execution environment is isolated from the host process environment.
- **Mechanism**: `ExecutorOptions.secureEnv` defaults to `true` in production, blocking `process.env` inheritance.
- **Benefit**: Prevents accidental leakage of host secrets (e.g., AWS keys) into child processes.

### 4.5 Topology Boundary (`NavigationExtension`)
- **Boundary**: "Where" code runs is isolated from "what" code runs.
- **Mechanism**: `NavigationExtension` uses `fork()` to add `TopoGrant<T>`. Navigation is a state transition, not a side effect.
- **Benefit**: You cannot accidentally run a command on the wrong host; the type system enforces location.

### 4.6 Secret Boundary (`SecretsExtension`)
- **Boundary**: Secrets are never stored in the Kernel or Session state.
- **Mechanism**: The Session holds a *reference* to a `SecretResolver` (via `SecretsExtension`).
- **Benefit**: Secrets are fetched Just-In-Time and never serialized with the session state.

---

## 5. The Executor Stack (Trace to Metal)

The path from a client command to bare metal involves multiple layers of abstraction.

1.  **Client Layer**: `ExecService.exec('cmd')`
    -   Checks grants (`mode:real`, `mode:trace`).
    -   Selects the appropriate mode.
2.  **Core Layer**: `ExecutorExtension`
    -   Selects the registered `IExecutor` strategy.
3.  **Infrastructure Layer**: `IExecutor` Implementation
    -   **`TraceExecutor`**: Returns the command string (No side effects).
    -   **`RealExecutor`**: Spawns a process (Node `child_process` or SSH).
    -   **`MockExecutor`**: Returns predefined mock data.
4.  **Bare Metal**: The actual OS process.

---

## 6. Architecture Map

```mermaid
graph TD
    subgraph "Client Layer (@mset/client-phoenix)"
        K[Frozen Kernel] -->|use()| S[Services]
        S -->|ExecService| E[Executor]
        S -->|NavService| N[Navigation]
        S -->|LazyService| L[Lazy/Plan]
    end

    subgraph "Core Layer (@mset/core)"
        S -->|uses| Session[Session<G>]
        Session -->|validates| Grants[Grants]
        Session -->|delegates| Ext[DomainExtension]
        Ext -->|resolves| Secrets[SecretProvider]
        Ext -->|routes| Topology[TopologyGraph]
    end

    subgraph "Infrastructure"
        E -->|runs on| Host[Target Host]
        N -->|forks| Session
    end
```

---

## 7. Violations & Legacy Artifacts

> **⚠️ CRITICAL**: The following terms are "poisoned" and represent legacy concepts that have leaked into the modern codebase.

### 7.1 The "Provider" Landmine
- **Status**: **VIOLATION**.
- **Source**: Legacy `client-fluent` paradigm.
- **Current State**: Still exists as `type Provider` in `@mset/core/session/src/types.ts`.
- **Correct Term**: **`Service`** (Client Layer) or **`Extension`** (Core Layer).
- **Action**: Treat `Provider` in Core as a legacy artifact. Do not use "Provider" in new Client code.

### 7.2 The "Context" Pollution
- **Status**: **VIOLATION**.
- **Source**: `docs/design/provider-icontext-architecture.md`.
- **Current State**: Pervasive in `client-phoenix` (e.g., `ChainWithContext`, `ContextFeatureProviders`).
- **Correct Term**: **`Session`**.
- **Action**: Read "Context" as "Session". The Kernel holds a *Session*, not a Context.

---

## 8. Glossary: Legacy vs. Modern

| Term | Paradigm | Definition |
| :--- | :--- | :--- |
| **`FluentChainBuilder`** | 🔴 Legacy | The monolithic builder class. **Avoid.** |
| **`assertGrant`** | 🔴 Legacy | Old term for grant assertion. |
| **`defineProvider`** | 🔴 Legacy | Builder for providers with module-level requirements. |
| **`Provider`** | 🟡 Poisoned | Legacy term still present in Core. Prefer **Service**. |
| **`Context`** | 🟡 Poisoned | Outdated term for **Session**. |
| **`Service`** | 🟢 Modern | The public-facing unit of functionality (with metadata). |
| **`Plugin`** | 🟢 Modern | The raw interface for adding methods to a kernel. |
| **`claim()`** | 🟢 Modern | The act of validating and acquiring a grant. |
| **`SplitAPI`** | 🟢 Modern | Pattern separating safe vs. unsafe methods. |
| **`Session`** | 🟢 Modern | The fundamental execution environment. |
| **`DomainExtension`** | 🟢 Core | The mechanism for adding system capabilities (likely **Module**). |
| **`ChainProjection`** | 🟢 Modern | Mechanism for transforming kernel types (evolution). |

---

## 9. Developer & Domain Boundaries

### 9.1 The Layer Decision Matrix

| Goal | Layer | Implementation | Encapsulation |
| :--- | :--- | :--- | :--- |
| **"I want to orchestrate existing capabilities."** | **Feature Layer** | `GrantAwarePlugin` | **Type Hiding**: Exposes high-level API only. |
| **"I want to add a new infrastructure capability."** | **Service Layer** | `DomainService` | **Facade**: Delegates to Core Extensions. |
| **"I want to change how the system works."** | **Core Layer** | `DomainExtension` | **Logic**: Implements the complexity. |

### 9.2 Anti-Patterns
- ❌ **Leaking Core Types**: A Feature Plugin returning a raw `Session`.
- ❌ **Client Logic**: Implementing complex routing logic in `NavigationService` instead of `NavigationExtension`.
- ❌ **Using "Provider"**: Naming a new service `MyProvider`. Use `MyService`.
