# MSET Conceptual Model

*From philosophy to structure. This document makes the metaphors precise and describes how MSET concepts relate to each other.*

---

## Part 1: The Neighborhood Metaphor

### The Void

Imagine a space before anything exists. Not empty — *undefined*. All possibilities are latent. No decisions have been made, no constraints established.

This is the **void**.

The void is not "nothing." It's "anything, not yet chosen." The void is pure potential without commitment.

In MSET, the void is the starting point. Before you add capabilities, before you claim grants, before you establish topology — there is the void. Everything is possible because nothing is concrete.

### The Blob

Now imagine an observer enters this void. The observer doesn't just exist in the space — the observer begins to *shape* it. By the act of observation, by making choices, the observer causes the void to differentiate.

This observer is the **blob**.

The blob is amorphous — it has identity but not fixed form. It is the resident of the neighborhood it is helping to create. The blob is not external to the system; it is *within* the system, experiencing the bounded region from inside.

The word "blob" is chosen deliberately. Not "agent" (too loaded). Not "user" (too passive). The blob is a formless thing taking shape, and the shape it takes depends on the capabilities it acquires.

### The Neighborhood

As the blob makes choices — claiming grants, attaching services, establishing topology — the void differentiates into a **neighborhood**.

The neighborhood is the bounded region of operation. It defines what is real, what is possible, what exists for this particular blob.

Different blobs can inhabit different neighborhoods. A blob with `sec:PROD_KEY` lives in a neighborhood where production access exists. A blob without that grant lives in a neighborhood where production access is absent — not forbidden, *absent*.

The neighborhood metaphor emphasizes containment. You operate within your neighborhood. The boundaries are your grants, your topology, your capabilities. What lies outside isn't merely inaccessible — it doesn't exist in your neighborhood.

### Building vs Operating

There are two distinct phases of working with MSET:

**Phase 1: Building the Neighborhood**

In this phase, you are *constructing* the bounded region. You decide what capabilities to include, what grants to require, what topology to establish. You are the architect, shaping the void into a specific neighborhood.

**Phase 2: Operating Within the Neighborhood**

In this phase, you are *using* what was built. You see a control panel of buttons. You press buttons to perform actions. The buttons available to you depend on what was established during the building phase.

The mental shift between these phases is important:

- When building: "What should be possible in this neighborhood?"
- When operating: "What can I do with what's here?"

The Feature Registry, in implementation terms, is the membrane between these phases. It records what was built; it surfaces what's available.

---

## Part 2: The Factory Sequence

### mset() — The Primitive

Everything begins with `mset()`.

This is the factory that creates the primitive — the undifferentiated kernel from which everything grows. The name "MSET" references the Mandelbrot Set, a mathematical structure where a simple formula creates infinite complexity.

`mset()` returns something minimal. It has the ability to evolve (morph into new forms) but little else. It is the seed.

### Morph → AttachCapability

The first evolution is typically to acquire the ability to attach additional capabilities.

A pure blob can only evolve. An attachable blob can both evolve *and* attach. This distinction matters because attachment is the primary growth mechanism — the way clients accumulate functionality.

```
mset() → pure blob (can evolve)
    ↓ morph(AttachCapability)
attachable blob (can evolve AND attach)
```

### Attach → Services

Once attachable, the blob begins to grow. Each service attached extends the blob with new capabilities:

```
attachable blob
    ↓ attach(SecretService)
blob with secret handling
    ↓ attach(TopologyService)  
blob with secret + topology
    ↓ attach(ExecutorService)
blob with secret + topology + execution
```

Each attachment extends the blob's type. The socket pattern (described later) ensures these extensions accumulate in the type system.

### Profile Application

A **profile** is a preset configuration that applies multiple attachments at once. Rather than manually attaching each service, you apply a profile that encapsulates the standard configuration.

```
kernel
    ↓ apply(MSET01ClientProfile)
fully-configured client
```

The profile is a convenience, but also a point of control. Teams can define profiles that enforce their standards. Agents can be given profiles that limit their capabilities.

### The Full Progression

```
Void
  ↓ mset()
Pure Blob
  ↓ morph(AttachCapability)
Attachable Blob (Kernel)
  ↓ attach(services...) or apply(profile)
Client
  ↓ (use)
Control Panel
```

The control panel is what developers interact with. It exposes buttons for the capabilities the client has acquired.

---

## Part 3: Grants and Claims

### Grants as Keys

A **grant** is a key that enables a capability.

The metaphor is precise: a grant is a *key*, not a *lock*. The grant gives you the ability to *attempt* an action. Whether the action succeeds depends on external factors — the lock.

MSET provides the key. External systems (IAM, RBAC, OPA, Sentinel, the vault, the network) provide the lock.

This separation is important:

- **Compile-time visibility:** Before anything runs, you can see exactly which keys the code will attempt to use
- **Auditability:** Claims are recorded; you can trace which keys were requested
- **Policy separation:** "Which keys exist" is MSET's job; "which keys work" is the external system's job
- **Fail-fast with cause:** When a key doesn't work, you know the lock rejected it, not that the key was never attempted

### Grant Naming

Grants use a namespaced format: `namespace:identifier`

Standard namespaces:
- `sec:` — Secrets (SSH keys, API tokens, passwords)
- `topo:` — Topology (servers, services, endpoints)
- `mode:` — Execution mode (trace, mock, dryrun, real)
- `rbac:` — Role-based access (custom validation grants)

Examples:
- `sec:SSH_KEY_PROD`
- `topo:PROD_SERVER_01`
- `mode:real`
- `rbac:deploy_approved`

Custom namespaces can be defined for domain-specific needs.

### Claims as Intent Expression

A **claim** is a declaration of intent.

When code claims a grant, it's saying: "I need access to this capability, and I expect it to be available at runtime."

The claim is an *expression*, not a *check*. You're not asking "do I have this?" — you're stating "I need this."

**Compile-time effect:** The claim adds the grant to the type's grant set. Methods that require this grant become available.

**Runtime effect:** The system validates that the claimed grant is resolvable. If not, execution fails with a clear error.

**Audit effect:** The claim is recorded. Someone reviewing the audit trail can see exactly what was claimed.

### The Claim → Validate → Execute Flow

```
1. Code claims grant
   ↓
2. Type system includes grant requirement
   ↓
3. Methods requiring grant become visible
   ↓
4. At execution, grant is validated
   ↓
5. If valid, executor resolves and acts
   ↓
6. Result returned (secret never exposed)
```

The key insight: steps 1-3 happen at compile time. The developer gets immediate feedback about what's available. Steps 4-6 happen at runtime, but the foundation was laid at compile time.

### Grant Requirements vs Grant Provisions

Some operations **require** grants — you must have them to proceed.

Some operations **provide** grants — completing them adds grants to your set.

For example:
- `claim('sec:SSH_KEY')` is a **requirement** — you're stating you need this grant
- `validateRBAC(policy)` might be a **provision** — if validation passes, it adds `rbac:validated` to your grants

This allows chained validation:

```
client
    .claim('sec:SSH_KEY')         // Require secret grant
    .ssh('prod-server')            // Require topology access
    .validateRBAC(policy)          // Provides rbac:validated
    .exec('deploy.sh')             // Requires rbac:validated
```

The `exec()` method only appears if `rbac:validated` is in the grant set. The validation step produces the grant that enables execution.

---

## Part 4: The Control Panel

### Buttons Appear Based on Grants

The **control panel** is the interface the developer sees. It presents buttons for available capabilities.

But the control panel is not a static list of all possible buttons. It shows *only the buttons you have grants for*.

If you lack `sec:SSH_KEY`, there is no `ssh()` button on your panel. Not a grayed-out button. Not a button that shows an error. *No button*.

### Facades Hide Unavailable Capabilities

A **facade** is an interface that presents only what's available.

The facade doesn't *deny* access to missing capabilities — it *hides* them. The distinction is important:

- **Denial:** "You tried to do X but can't" — failure happens at attempt
- **Hiding:** "X doesn't appear as an option" — failure is impossible because there's nothing to attempt

Facades make the wrong path absent, not forbidden.

### The Perspective Shift

When looking at a control panel, you're experiencing the result of two perspectives:

**The architect's perspective:** "What did I make possible?"

This is the view from building — what grants were required, what profile was applied, what capabilities were attached.

**The operator's perspective:** "What can I do now?"

This is the view from using — what buttons are present, what actions are available.

The control panel is the translation layer. It takes what was built and presents what can be used.

### Why Absence Is Better Than Denial

Consider an agent trying to perform an operation.

**With denial:** The agent attempts the operation. The system denies it. The agent, being resourceful, looks for workarounds.

**With absence:** The agent doesn't see the operation as an option. There's nothing to work around because there's nothing to attempt.

Absence eliminates a category of creative workaround. You can't bypass what doesn't exist.

---

## Part 5: Modes as Validation Layers

### The Four Standard Modes

MSET defines four standard execution modes, each representing a point on the spectrum from "no effects" to "full effects."

**Trace Mode**
- See what *would* happen without any external effects
- Useful for debugging and understanding flow
- No network calls, no state changes, no side effects

**Mock Mode**
- Simulate responses without touching real systems
- Useful for testing and development
- External calls are intercepted and replaced with mock data

**Dryrun Mode**
- Validate against real systems without making mutations
- Useful for verification and pre-flight checks
- Read operations execute; write operations are simulated

**Real Mode**
- Full execution with all effects
- Production mode
- Everything happens for real

### Modes Are Grants

Modes aren't just runtime switches — they're grants.

To execute in real mode, you must claim `mode:real`. This makes mode selection explicit and auditable.

```
client
    .claim('mode:real')    // Explicit claim of mode
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .exec('deploy.sh')
```

If `mode:real` isn't claimed, the `exec()` that actually runs might not be available — or might behave differently.

### Custom Modes

The mode system is extensible.

If your organization needs a `mode:staging_validation` or `mode:compliance_check`, you can define it. The mode grant system doesn't distinguish between built-in and custom modes.

This enables domain-specific validation layers without modifying the core system.

---

## Part 6: The Socket Pattern

### The Generic Parameter T

In the type system, types like `Blob<T>` carry a generic parameter `T` that represents the accumulated capabilities.

When you attach a service, `T` grows:

```
Blob<{}>                              // No capabilities
    ↓ attach(LoggingService)
Blob<{ log: Function }>               // Has logging
    ↓ attach(MetricsService)
Blob<{ log: Function, track: Function }>  // Has logging + metrics
```

The socket pattern means `T` is an "open socket" that accumulates type information as the blob develops.

### Self-Referential Extension

The attach mechanism returns a new type that includes everything previous plus the new capability.

This is self-referential: `attach()` returns something that also has `attach()`, but with a richer type:

```
interface Attachable<T> {
    attach<A>(service: Service<A>): Attachable<T & A>
}
```

This enables infinite chaining with accumulating types.

### Type-Level Capability Tracking

Grants are tracked at the type level, not just the runtime level.

A client with `sec:SSH_KEY` has a different type than a client without it. Methods that require `sec:SSH_KEY` only appear on clients whose type includes that grant.

This is what enables compile-time absence. The type system literally doesn't include methods you can't use.

---

## Part 7: Summary

The MSET conceptual model can be summarized as:

1. **The Void → Neighborhood progression:** From undifferentiated potential to bounded capability

2. **The Factory sequence:** `mset()` → morph → attach → profile → client

3. **Grants and Claims:** Keys to capabilities, expressed as intent, resolved at execution

4. **The Control Panel:** Buttons that appear based on grants, facades that hide unavailable options

5. **Modes as validation layers:** Trace → Mock → Dryrun → Real, each a grant to claim

6. **The Socket pattern:** Type parameter accumulation for compile-time capability tracking

These concepts work together to create a system where:
- The safe path is the obvious path
- The wrong path is absent, not forbidden
- Secrets are used without being possessed
- Everything is explicit, auditable, and visible

---

*Continue to [Technical Specification](technical-specification.md) for detailed semantics of grants, claims, and execution.*
