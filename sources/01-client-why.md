# Why Project MSET 01-Client?

## The Orchestration Layer, Not a Replacement

Project MSET 01 doesn't replace your existing tools. It makes them work together **safely**.

| What You Might Expect | What We Actually Do |
|----------------------|---------------------|
| Replace Terraform | Wrap Terraform with typed services |
| Replace Ansible | Wrap Ansible with typed services |
| Replace Docker | Integrate `docker compose` via service |
| Invent new state | **Respect existing state**, add capability gates |

---

## Standing on Giants

We believe the best infrastructure tools already exist:

- **Terraform** for declarative state management
- **Ansible** for configuration management
- **Docker/Compose** for container orchestration
- **SSH** for remote execution

The gap isn't in these tools—it's in **safely composing** them.

### The Problem

```bash
# This works... until it doesn't
ssh prod-server "cd /app && terraform apply"
ansible-playbook deploy.yml --limit prod
docker compose up -d
```

Each tool is excellent. But combining them is:
- **Error-prone** - Wrong host? Wrong order? Wrong secrets?
- **Untyped** - Bash doesn't know what's production vs dev
- **Unsafe** - No guardrails prevent dangerous operations

---

## The "Opt-In" Principle

Traditional frameworks force you to buy into their entire ecosystem. Project-MSET 01 is different: **You only pay for what you use.**

The core is tiny. Everything else is an extension.

```typescript
// Start with a blank slate
const session = createSession();

// Opt-in to features you need
const secureSession = session
    .extend(new SecretService(vault))
    .extend(new GuardService());
```

---

## Type-Safe Composition

The core insight: infrastructure operations should be **type-checked** like application code.

### Capability Gates

```typescript
// You literally cannot call dangerous operations without elevation
const session = createSession();
// session.exec(...) // ❌ Compile error: Missing 'execute' grant

const realSession = await session
    .claim(capGrant('execute'))
    .then((validatedClaim) => session.fork(validatedClaim));

await realSession.exec('ls -la'); // ✅ Safe
```

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| **Don't reinvent** | Use Docker, Terraform, Ansible |
| **Add safety** | Type system prevents dangerous ops |
| **Opt-In** | Pay only for what you use |
| **Fail fast** | Compile-time errors > runtime crashes |
| **Audit everything** | Every operation is traceable |

We're not a new infrastructure tool. We're the **type-safe glue** that makes your existing tools work together safely.
