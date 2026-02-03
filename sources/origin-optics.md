# The Optics of MSET

> *"MSet is a mechanism for a Director to grind a set of optical lenses. When an Actor wears these lenses, the raw complexity of the universe is blocked out, and a specific, simplified, gamified reality is projected in its place."*

This document explores a deeper metaphor for understanding MSET. If [UNDERSTANDING_MSET.md](./UNDERSTANDING_MSET.md) explains *what* MSET does, this explains *how it feels* to build with it.

Start wherever makes sense to you.

---

## Level 1: The Wizard and the Spell

You are a wizard. You want to cast a spell—let's say, *Fireball*.

You open your **spellbook**. If Fireball is in your book, you can cast it. If it's not in your book, you *cannot even attempt* to cast it. You don't get an error. You don't get denied. The spell simply isn't in your reality.

This is the core insight: **the spellbook defines what's possible**.

But here's the deeper question: *who writes the spellbook?*

---

## Level 2: The Rules of Magic

Before the game begins, someone defines how magic works.

> "Fire burns. Water extinguishes. Teleportation requires line of sight."

These rules aren't enforced by referees who stop you mid-game. They're **structural**—the game world is *built* from them. If no one defined gravity, you don't fall. You don't break a rule; there is no rule to break.

When children play make-believe, they do this naturally:

> "I'm the wizard. You're the dragon. This stick is a wand. Fire works like *this*."

If they didn't describe fire, fire doesn't exist. This is **structural absence**.

---

## Level 3: The Shadow Wizard

Here's where it gets interesting.

When you (the developer) define the rules, you're standing *outside* the game. You can see all the pieces. You're holding the spellbook, deciding what goes in it.

When you (or an agent) *plays* the game, you step *inside*. You put on the glasses. Now you can only see what the spellbook shows.

But there's a twist: **you're not fully present in the spell world**.

What enters the game isn't *you*—it's a **shadow** of you. A projection. The shadow wizard can only do what the rules allow. It doesn't "choose" to follow the rules; it's *made of* the rules.

| Perspective | Who You Are | What You See |
|-------------|-------------|--------------|
| **Director** (outside) | The rule-maker | The full game system, all primitives |
| **Actor** (inside) | The shadow projection | Only what the spellbook permits |

The shadow wizard *is* the constrained interface. It's you, filtered through the profile.

---

## Level 4: Casting the Spell

When your shadow wizard casts *Fireball*, four things happen:

### 1. Definition (Before the Game)

The rules of magic were already defined. The profile says:
- "Fireball exists"
- "Fireball requires a `mode:real` incantation to actually burn"
- "Fireball travels through topology"

### 2. Invocation (The Wizard Speaks)

Your shadow wizard says:

```typescript
const result = await client.exec('uptime');
```

The wizard knows *what* they want. They don't know *how* magic works.

### 3. Resolution (The Fabric of Magic)

This is the hidden layer. Between invocation and impact, the spell passes through the **laws of magic**—the cross-cutting concerns:

| Law of Magic | What It Resolves | 01 Client Extension |
|--------------|------------------|---------------------|
| **Secrets** | "Do I need a vault password?" | `SecretsExtension` |
| **Topology** | "Am I routing through a jump box?" | `TopologyExtension` |
| **Navigation** | "How do I get from here to there?" | `NavigationExtension` |
| **Mode** | "Am I in trace mode or real mode?" | `ModeExtension` |
| **Claims** | "Do I have permission to do this?" | `ClaimExtension` |

The shadow wizard doesn't see this. The magic *bends* the intent.

### 4. Collapse (The Executor)

All the entangled requirements are now resolved. The **Executor** receives a fully-formed instruction:

- In **trace mode**: The fireball is imagined. Logged. No consequences.
- In **real mode**: The fireball explodes. The command runs. Reality changes.

The Executor doesn't "think" about routing or permissions. That was already solved by the physics of magic.

---

## Level 5: The Lens Stack

Profiles aren't settings—they're **optical layers** that stack.

### Layer 1: The Void (MSet Primitives)

Raw materials: `Session`, `Grant`, `Topology`, `Secret`. They can describe *anything* but describe *nothing* until shaped.

### Layer 2: The Domain (Profile A)

Apply the "Infrastructure" profile. Now MSET *becomes* the 01 Client:
- "Sessions traverse network topology"
- "Secrets are SSH keys and vault tokens"
- "Execution modes control real vs. traced commands"

### Layer 3: The Context (Profile B)

The developer weaves further:
- "We're working with Terraform on AWS"
- "We can reach `prod-web-1` through `jump-box`"
- "We have `SecGrant<'SSH_KEY'>` claimed"

Each profile-layer *refines* the projection. The shadow wizard sees less and less of the raw universe—and exactly what it needs.

---

## Level 6: The Projective Lens

Standard lenses receive light from outside and focus it for the viewer:

```
Reality → Lens → Eye
```

MSET lenses work in reverse. They take an *internal definition* and **project a constrained reality outward**:

```
Profile Definition → Lens → Projected Reality
```

The shadow wizard doesn't receive reality—it *projects* its limited interface onto reality. If the profile doesn't define SSH, the wizard can't see SSH. It's not filtered out; it was never projected in.

This is the **AR visor** model: the lens paints a UI over the raw world. If the AR doesn't highlight a door, you cannot walk through it.

---

## Level 7: Implementation — The Laws of Magic

The "laws of magic" are implemented as **DomainExtensions** in the 01 client. Here's how they map:

### SecretsExtension

The law: *"Ingredients appear when needed, but are never stored."*

```typescript
class SecretsExtension implements DomainExtension {
    readonly name = 'secrets';
    
    async onSecretResolve(key: string, session: Session<Grant>): Promise<string | null> {
        const resolution = await this.provider.resolve(key);
        return resolution?.value ?? null;
    }
}
```

When a spell requires a secret (the SSH key, the vault password), the SecretsExtension resolves it *at the moment of need*. The secret is never "held" by the session—it flows through and disappears.

### TopologyExtension

The law: *"You can only walk paths that exist in the map."*

```typescript
class TopologyExtension implements DomainExtension {
    readonly name = 'topology';
    
    checkNetworkRequirement(requirement: NetworkRequirement, targetId: string, session: Session<Grant>): boolean {
        // Checks if direct-ssh or tunnel exists between current location and target
    }
}
```

When the spell needs to reach a node, TopologyExtension checks if the path is traversable. If not, the spell *cannot be cast*—not because it's denied, but because the route doesn't exist.

### ModeExtension

The law: *"Imagination precedes reality."*

```typescript
interface CoreModeAPI<G extends Grant> {
    setModeReal(): Promise<Session<G | ModeRealGrant>>;
    setModeTrace(): Promise<Session<G | ModeTraceGrant>>;
    setModeMock(): Promise<Session<G | ModeMockGrant>>;
}
```

Every session starts in trace mode—imagining the spell. To actually cast (execute), you must claim `mode:real`. This is the transition from thought to action.

### NavigationExtension

The law: *"Movement is a state change, not an action."*

```typescript
interface CoreNavigationAPI<G extends Grant> {
    navigateTo<H extends string>(nodeId: H, options?: NavigationOptions): Promise<Session<G | TopoGrant<H>>>;
}
```

When the shadow wizard "moves" to a new location, it doesn't *move*—it creates a new session at that location. The original session still exists. Navigation is forking reality.

### ExecutorExtension

The law: *"The wand selects the wizard."*

```typescript
function getExecutor<G extends Grant>(session: Session<G>): IExecutor | undefined {
    return selectExecutor(session.grants as Grant[]);
}
```

The executor (the thing that actually runs commands) is *selected based on your grants*. You don't choose SSH vs. Docker vs. WebAssembly—your grants determine which executor can serve you.

---

## Level 8: Wave Function Collapse

Quantum mechanics has a concept: a particle exists in all possible states until observed. Observation *collapses* the wave function into a single outcome.

MSET works the same way.

During **Resolution** (Level 4, step 3), the spell exists in superposition:
- All possible secret sources
- All possible routes through topology
- All possible executors

When the Executor runs, the wave function **collapses**. One path is taken. One secret is used. One command is executed.

The MSET extensions are the **hidden variables** that determine the collapse—but they're deterministic. Given the same session state and the same spell, the same outcome occurs.

---

## Level 9: The Grand Unified View

MSET is an **optical engine for software intent**.

- The **Agent** provides the light (intent)
- **MSet** provides the optics (lenses/prisms)
- The **Profile** is the prescription

```
┌─────────────────────────────────────────────────────────────────┐
│                        DIRECTOR VIEW                             │
│  (Holding the lenses, defining rules, weaving profiles)         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐            │
│  │ Void Layer  │ → │ Domain Layer│ → │ Context     │            │
│  │ (Primitives)│   │ (01 Client) │   │ (Your Setup)│            │
│  └─────────────┘   └─────────────┘   └─────────────┘            │
│                                                                  │
│                           ↓ PUT ON GLASSES                       │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                        ACTOR VIEW                                │
│  (Shadow wizard, inside the game, sees only the spellbook)      │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  SPELLBOOK (Type-Safe API)                                  │ │
│  │                                                              │ │
│  │  ✓ uptime()      ✓ navigate('prod')    ✓ setModeReal()     │ │
│  │  ✗ rmRf()        ✗ navigate('secret')  ✗ rotateSecrets()   │ │
│  │                                                              │ │
│  │  (Unavailable spells don't appear—not denied, absent)       │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  INVOCATION → RESOLUTION (Magic) → COLLAPSE (Executor)          │
│                    ↓                                             │
│  ┌─────────┐ ┌───────────┐ ┌────────────┐ ┌─────────┐           │
│  │ Secrets │ │ Topology  │ │ Navigation │ │ Mode    │           │
│  │Extension│ │ Extension │ │ Extension  │ │Extension│           │
│  └─────────┘ └───────────┘ └────────────┘ └─────────┘           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Summary: The Levels

| Level | Core Insight |
|-------|--------------|
| 1 | The spellbook defines what you can cast. |
| 2 | Rules are structural—built in, not enforced. |
| 3 | The actor is a shadow projection of the director. |
| 4 | Spells pass through hidden laws (extensions) before impact. |
| 5 | Profiles stack like lens layers, refining the projection. |
| 6 | The lens projects outward—reality conforms to your rules. |
| 7 | Extensions implement secrets, topology, mode, navigation, claims. |
| 8 | Resolution is superposition; execution is wave collapse. |
| 9 | MSET is an optical engine for software intent. |

---

## Where to Go

| You want... | Read... |
|-------------|---------|
| The fundamentals | [UNDERSTANDING_MSET.md](./UNDERSTANDING_MSET.md) |
| To join the network | [START_HERE.md](./START_HERE.md) |
| The protocol details | [PROTOCOL.md](./PROTOCOL.md) |

---

*The lens grinds the rules. The rules project your shadow. The shadow casts the spell.*

