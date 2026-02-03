# MSET Glossary

*Precise definitions for all terms used in MSET documentation. This glossary is the foundation — all other documents reference these definitions.*

---

## Core Primitives

### Void
The state before differentiation. The void is pure potential: all possibilities exist, no commitments have been made. Nothing is concrete, nothing is constrained.

In code, the void is what exists before any capabilities have been added. It is not "nothing" — it is "anything, not yet decided."

**Related:** Blob, Kernel

---

### Blob
The observer within the void. The blob is an entity that has begun to take shape but has not yet fully differentiated. It represents the perspective of being *inside* a bounded region, looking out at what might be possible.

The term "blob" emphasizes that the entity is amorphous — it has identity but not yet fixed form. The blob is the resident of the neighborhood it is helping to create.

**Distinct from Void:** The void is the space; the blob is the observer within that space.

**Related:** Void, Kernel, Neighborhood

---

### Kernel
The minimal functional unit. A kernel is a blob that has acquired foundational capabilities — enough to be useful, but not yet specialized for a particular domain.

The kernel has the ability to attach additional capabilities (services) and to evolve into different forms (projections). It is the seed from which more complex clients grow.

**Related:** Blob, Client, Service, Projection

---

### Client
A fully-formed entity with an attached profile and domain-specific capabilities. The client is what developers interact with — the "control panel" that exposes buttons for available operations.

The progression is: Void → Blob → Kernel → Client

**Related:** Kernel, Profile, Control Panel

---

### Neighborhood
The bounded region of operation. The neighborhood is created by the grants, topology, and capabilities that have been established. It defines "what is real" for the resident (blob/client) within it.

The neighborhood metaphor emphasizes that MSET creates a contained environment where the rules of possibility are determined by what has been modeled.

**Related:** Blob, Grant, Topology

---

## Capability System

### Grant
A key that enables a capability. Grants are typed strings that represent permissions or access rights. A grant does not *provide* a value — it enables the *use* of that value.

**Format:** `namespace:identifier`  
**Examples:** `sec:SSH_KEY`, `topo:PROD_SERVER`, `mode:real`, `rbac:validated`

**Key distinction:** A grant is a key, not a lock. The grant enables you to *attempt* an action. External systems (IAM, OPA, RBAC) determine whether the action *succeeds*.

**Related:** Claim, Capability, Facade

---

### Claim
A declaration of intent to use a grant. When code claims a grant, it is saying: "I need access to this capability, and I expect it to be available at runtime."

claiming is a **compile-time** action. The claim is visible in the type system. Code that requires a grant but does not claim it will not compile.

**Semantics:**
- At compile time: adds the grant to the type's grant set
- At runtime: validates that the grant is resolvable
- In audit: records that the claim was made

**Related:** Grant, Compile-Time Absence, Audit Trail

---

### Capability
Something the client can do, gated by grants. A capability is an action or set of actions that only becomes available when the required grants are present.

Capabilities are not checked at the moment of use — they are *present or absent* based on the grants in scope. If you lack the required grants, the capability's interface does not appear.

**Related:** Grant, Facade, Button

---

### Facade
An interface that hides capabilities you lack grants for. The facade presents only the buttons (capabilities) that are available given your current grants.

The facade is not a security mechanism in the traditional sense. It does not *deny* access — it makes the unavailable capabilities *invisible*. The wrong path is not forbidden; it is absent.

**Related:** Capability, Button, Control Panel

---

## Transformation Patterns

### Evolve / Morph
Transformative change. Evolution (or morphing) is a projection that may result in an entirely different type. The output need not resemble the input.

**Example:** A pure blob evolves into an attachable blob — the output has capabilities the input did not.

**Distinct from Attach:** Evolve is transformative (output type may differ). Attach is additive (output type extends input).

**Related:** Projection, Attach

---

### Attach / Use
Additive change. Attachment extends the client with new APIs without transforming its fundamental nature. The output type is the input type plus new capabilities.

**Example:** Attaching a logging service adds `log()` and `debug()` methods while preserving all existing capabilities.

**Distinct from Evolve:** Attach is additive (extends). Evolve is transformative (may replace).

**Related:** Service, Evolve

---

### Projection
A function that transforms a blob into a different shape. Projections are the mechanism of **evolve/morph** — they take an input type and produce an output type.

Projections can add capabilities, remove them, or fundamentally restructure the interface.

**Related:** Evolve, Service

---

### Service
A function that extends a blob with additional APIs. Services are the mechanism of **attach/use** — they add methods and properties to the client without changing its fundamental shape.

A service takes the current client and returns an API object, which is merged into the client.

**Related:** Attach, Projection

---

## Structural Concepts

### Control Panel
The interface of available buttons/capabilities. The control panel is the metaphor for what the developer sees when working with a fully-configured client.

The control panel is **not static**. Buttons appear and disappear based on the grants currently in scope. The control panel reflects what you *can* do, not what you *might* be able to do.

**Related:** Button, Facade, Capability

---

### Button
A single capability on the control panel. A button represents an action the client can take. Buttons only appear if the required grants are satisfied.

**Key insight:** You cannot press a button that doesn't appear. The absence of the button is the safety mechanism.

**Related:** Control Panel, Capability, Grant

---

### Socket Pattern
The generic parameter `T` that accumulates type information. In the code, types like `Blob<T>` carry their capabilities in the type parameter. As services are attached, `T` grows: `Blob<{}>` → `Blob<{log: Function}>` → etc.

This pattern enables self-referential type extension: each attachment returns a new type that includes all previous capabilities plus the new ones.

**Related:** Attach, Type-Level Tracking

---

### Profile
A preset configuration that attaches multiple services. A profile is a convenience for applying a standard set of capabilities to a kernel.

**Example:** The MSET01ClientProfile attaches secret handling, topology navigation, execution, and other standard capabilities in a single operation.

**Related:** Service, Kernel, Client

---

## Execution Model

### Executor
The only exit to reality. The executor is the component that actually performs operations — running commands, making API calls, accessing resources.

**Critical property:** The executor resolves secrets. When code claims a secret grant, the executor retrieves the actual secret value at execution time and uses it. The calling code never sees the secret.

**Related:** Mode, Secret Resolution, Audit Trail

---

### Mode
The execution context. Modes determine how far toward reality the executor will go.

**Standard modes:**
- **Trace:** See what would happen; no external effects
- **Mock:** Simulate responses; no external effects
- **Dryrun:** Validate against real systems; no mutations
- **Real:** Full execution with all effects

Modes are grants. You must claim `mode:real` to execute real operations.

**Related:** Executor, Grant, Validation

---

### Audit Trail
The complete record of claims and actions. Every claim made, every execution performed, every result returned is recorded in the audit trail.

The audit trail provides **provenance** — you can trace any action back to the claims that enabled it.

**Related:** Claim, Executor, Provenance

---

### Lazy Chain
Deferred execution pattern. The lazy chain builds up a description of operations without executing them. Execution happens only when explicitly triggered.

**Pattern:** Build the chain → Validate the plan → Execute

This pattern enables insertion of validation, approval, or policy checks between construction and execution.

**Related:** Executor, Validation, Plan

---

## Safety Concepts

### Pit of Success
Design principle: the right path should be easier than the wrong path.

Most systems make the wrong path easy (one line of code) and the right path hard (configuration, documentation, multiple steps). MSET inverts this: the right path is the obvious path, and the wrong path requires explicit unsafe escapes.

**Related:** Compile-Time Absence, Unsafe

---

### Use Without Possession
The separation of permission-to-use from having the value. An agent can use an SSH key without ever seeing the key. The agent claims the grant; the executor resolves the secret; the result is returned.

**Critical property:** The secret never enters the agent's context. It cannot be logged, leaked, or exposed because the agent never has it.

**Related:** Grant, Executor, Secret Resolution

---

### Compile-Time Absence
Capabilities without grants don't appear, rather than failing at runtime. If you lack `sec:SSH_KEY`, the `ssh()` method literally does not exist on your client type.

This is distinct from runtime permission checks. The code doesn't compile if you try to use a capability you haven't claimed.

**Related:** Grant, Claim, Facade

---

### Known Unknowns
Things you know exist but don't have immediate access to. MSET handles known unknowns at compile time: you know there's an SSH key called `SSH_KEY`; you don't know its value; you claim it; the system resolves it at runtime.

**Distinct from Unknown Unknowns:** Things you don't know to model. MSET cannot help with unknown unknowns.

**Related:** Claim, Intent Expression

---

### Unsafe
The explicit escape hatch. When you truly need to bypass the capability system, `.unsafe` provides access. But using `.unsafe` is:
1. Explicit (requires deliberate syntax)
2. Audited (recorded in the audit trail)
3. Linted (warnings guide you toward proper solutions)

Unsafe is harder than the safe path, not easier.

**Related:** Pit of Success, Audit Trail, Linter

---

## Additional Terms

### Topology
The structure of navigation targets. Topology defines what servers, services, or endpoints you can navigate to. Topology grants (e.g., `topo:PROD_SERVER`) gate access to navigation.

---

### Secret Resolution
The process by which the executor retrieves actual secret values. Secrets are resolved at the last possible moment, used for their intended purpose, and never returned to the calling code.

---

### Intent Expression
The act of declaring what you expect to need. A claim is an expression of intent. The system validates that intent at runtime; the compile-time check ensures you cannot omit the expression.

---

### Provenance
The complete chain of evidence for how an action came to be. Provenance includes: which grants were claimed, which validations passed, what was executed, and what result was returned.

---

### Linter
Static analysis rules that guide developers toward the pit of success. Linters detect patterns that stray from the safe path and provide educational warnings explaining the better approach.

---

*End of Glossary*
