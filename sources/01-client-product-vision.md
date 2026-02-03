# Product Vision: Project-MSET 01

**"From Anywhere to Anywhere"**

## The Problem

Infrastructure tooling is fundamentally divided:

| Tool | Strength | Weakness |
|------|----------|----------|
| **Terraform** | Creating resources | Wants to destroy/recreate on drift |
| **Ansible** | Configuring resources | Requires knowing the delta upfront |
| **Bash/Python** | Imperative flexibility | Fragile, untyped, no guardrails |
| **AI Agents** | Reasoning | Hallucinate YAML, write unsafe shell |

**The gap**: There's no runtime client that lets you treat infrastructure as a programmable object—discovering current state, converging to desired state, and rolling back on failure.

## The Vision

Project-MSET 01 is the **Standard Library for Infrastructure Interaction**.

Just as the browser DOM allows JavaScript to manipulate web pages, Project-MSET 01 allows TypeScript (and AI Agents) to manipulate infrastructure.

### The Key Insight

> *"The 0→1 problem is just a special case of the anywhere→anywhere problem."*

We don't assume greenfield. We discover where you are, compute where you need to be, and take you there safely.

## Core Pillars

### 1. Pit of Success

**Make the right thing easy, the wrong thing hard.**

-   **Type-State Security**: Can't call `.exec()` until authorized
-   **Production Guards**: Dangerous commands blocked on prod by default
-   **Educational Guidance**: System teaches you the better pattern
-   **Opt-In Complexity**: Start simple, add features as you need them

### 2. Educational-First Design

**The tool is a teacher, not just an executor.**

When operators use Project-MSET 01, they don't just complete tasks—they learn their infrastructure. When things fail, they understand why. This is "Glass Box Orchestration": the *how* is exposed to build user competence.

### 3. Agent-First Architecture

**Built for a future where AI agents are the primary operators.**

-   **Structured I/O**: JSON over text, typed responses
-   **Dry Run by Default**: Agents can plan without side effects
-   **Guardrails**: Type system prevents hallucinated operations

### 4. Anywhere → Anywhere

**Not just 0→1, but current-state→desired-state.**

For IaaS platforms with regulated clients who drift at different rates:
-   Discover current configuration dynamically
-   Compute the remediation plan with explanations
-   Apply incrementally with automatic rollback
-   Generate compliance artifacts

### 5. The "DefinitelyTyped" of Infrastructure

**Crowd-sourced, type-safe ecosystem.**

Just as DefinitelyTyped allows the community to type the untyped web, Project-MSET 01 allows the community to type the untyped infrastructure.
-   **Open Platform Types**: Users define their own platforms (e.g., `linux:nixos`, `bsd:freebsd`).
-   **Community Services**: Users implement services for their specific needs and share them.
-   **Compiler-Checked Compatibility**: If a service requires `linux:alpine`, the compiler prevents it from running on `linux:debian`.

### 6. Universal Glue

**Embeddable orchestration that runs *within* your existing tools.**

Project-MSET 01 isn't just a standalone CLI—it's designed to be embedded:
-   **Run inside Ansible playbooks**: Python can invoke Node, and the client can be compiled to run anywhere.
-   **Supplement, don't supplant**: Enhance your existing playbooks with introspection and context they couldn't have otherwise.

The "white glove experience": if we can introspect and build a remediation plan, we will. Your existing tools execute; we provide the intelligence about *what actually needs to happen*.


## Use Cases

| Scenario | Project-MSET 01 Solution |
|----------|------------------|
| **Greenfield Deployment** | Type-safe chainable execution through any topology |
| **Configuration Drift** | Discovery → Diff → Remediation → Verification |
| **Secret Rotation** | Lazy satchel with scoped exposure |
| **CI/CD Testing** | Ephemeral containers with automatic cleanup |
| **Complex Rollouts** | State machine with checkpoints and rollback |

## Strategic Roadmap

### ✅ Horizon 1: The Foundation (Current)

-   **Opt-In Architecture**: `Session`, `Grant`, `DomainService`
-   **Core Features**: `GuardService`, `SecretService`, `TopologyService`
-   **Typed APIs**: `Ansible`, `Docker`, `Kubernetes`, `Terraform`, `Tailscale`
-   **Grant Typed Execution Modes**: Trace, Mock, Real

### 🔄 Horizon 2: The Ecosystem

-   Drift remediation framework
-   Compliance artifact generation
-   Expanded service library
-   Multi-platform secret transport (Windows, WASM)

### 🚀 Horizon 3: The Standard

-   Open source release
-   Cross-platform (AWS EC2/SSM, Kubernetes Pods, bare metal)
-   Enterprise certification integrations

## Success Criteria

1.  **Developer Preference**: A developer prefers Project-MSET 01 over a Bash script
2.  **AI Capability**: An agent can remediate drift without human intervention
3.  **Industry Adoption**: "Project-MSET 01" becomes the verb for infrastructure access
4.  **Regulated Trust**: Compliance officers trust the audit trail

---

*Built with the [Pit of Success](philosophy/pit_of_success.md) philosophy.*
