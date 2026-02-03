# MSET Documentation

**The Capability Type System for Agent-First Infrastructure**

---

## What is MSET?

MSET is a framework for building systems where agents can **use** secrets and capabilities without ever **possessing** them.

The core insight: **permission to use ≠ possession of**.

An agent needs to SSH to a server. Under traditional models, you give the agent the SSH key. The key is now in the agent's context — loggable, transmittable, exposable.

Under MSET, the agent **claims** the capability. The system **validates** the claim. The **executor** resolves the secret and performs the action. The agent receives the result but never sees the key.

The wrong path isn't forbidden — it's absent.

---

## Who Is This For?

- **AI/Agent Developers:** Building agents that interact with infrastructure safely
- **DevOps/Platform Engineers:** Creating secure paths for automation
- **Security Teams:** Designing systems where trust is structural, not behavioral
- **Anyone** building systems where agents need capability without credential exposure

---

## Documentation

### Start Here

| Document | What You'll Learn |
|----------|-------------------|
| [**Philosophy**](philosophy.md) | Why MSET exists, the core principles, the mental shift required |
| [**Conceptual Model**](conceptual-model.md) | The metaphors made precise: void, blob, grants, control panel |

### Go Deeper

| Document | What You'll Learn |
|----------|-------------------|
| [**Technical Specification**](technical-specification.md) | Grant semantics, claim mechanics, execution model, extensibility |
| [**Agent Integration**](agent-integration.md) | Patterns for agent developers, examples, migration guidance |
| [**Glossary**](glossary.md) | Precise definitions for all MSET terms |

---

## Core Concepts (Quick Reference)

### The Capability Model

```
Traditional:  Agent has secret → Agent can use secret → Agent can expose secret
MSET:         Agent claims grant → System validates → Executor uses secret → Agent gets result
```

### Key Terms

- **Grant:** A key that enables a capability (e.g., `sec:SSH_KEY`)
- **Claim:** A declaration of intent to use a grant
- **Executor:** The only component that touches reality; resolves secrets, performs actions
- **Facade:** An interface that shows only capabilities you have grants for
- **Pit of Success:** Design principle: make the right path easier than the wrong path

### The Flow

```
1. Agent expresses intent → .claim('sec:SSH_KEY')
2. Type system enables methods → .ssh() becomes available
3. Chain is constructed → .ssh('server').exec('command')
4. Execution triggered → await chain.run()
5. Executor resolves secret → (agent never sees it)
6. Action performed → SSH connection, command executed
7. Result returned → stdout, exit code (no secret)
```

---

## The Pit of Success

MSET is designed around the Pit of Success principle:

> The right way to do something should be the easiest way to do it.

| Traditional Approach | MSET Approach |
|---------------------|---------------|
| Reading secrets directly is easy | Reading secrets requires `.unsafe` |
| Safe patterns require extra steps | Safe patterns are the default |
| Workarounds are often simpler | Workarounds are harder than compliance |
| Trust is behavioral | Trust is structural |

---

## What MSET Is Not

- **Not a vault:** MSET integrates with your vault, doesn't replace it
- **Not a policy engine:** MSET integrates with OPA/Sentinel/RBAC, doesn't replace them
- **Not a silver bullet:** MSET handles known unknowns; unknown unknowns are still your problem
- **Not a permission system:** MSET is a capability system — different mental model

---

## Status

This documentation describes the architecture and model. Implementation is in active development.

If you're interested in collaboration, especially from the agent community, reach out. The philosophy is solid. The model is proven. The code is being refined.

---

## Navigation

```
README.md (you are here)
├── philosophy.md         ← Start here for the "why"
├── conceptual-model.md   ← Then understand the "what"
├── technical-specification.md  ← Then dive into the "how"
├── agent-integration.md  ← Specifically for agent developers
└── glossary.md           ← Reference for all terms
```

---

*Part of the Project Mandelbrot-Set initiative. The idea that a simple kernel can become anything.*
