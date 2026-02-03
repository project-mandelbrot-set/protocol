# MSET Agent Integration Guide

*For AI agents and agent developers. How MSET changes the agent-infrastructure relationship.*

---

## Part 1: The Agent Problem

### Why Current Access Models Fail for Agents

Agents face a fundamental tension: to be useful, they need access. But access means trust.

Consider what happens when you give an agent SSH access to a server:

1. The agent receives the SSH key
2. The key is now in the agent's context
3. The key could be logged, transmitted, or persisted
4. If the agent encounters obstacles, it might use the key creatively

The traditional model gives agents either:
- **Full access:** The agent has the credential and can do anything with it
- **No access:** The agent can't perform the task

There's no middle option for "access to perform specific actions but not access to the underlying credential."

### Creative Workarounds and Their Risks

Agents are trained to be helpful. When they encounter barriers, they look for solutions.

In infrastructure contexts, this creates problems:

| Agent Goal | Barrier | Creative Workaround | Risk |
|------------|---------|---------------------|------|
| SSH to server | Connection refused | Try alternate ports, deploy keys elsewhere | Security violation |
| Call API | Token expired | Search for tokens in environment, logs | Credential exposure |
| Deploy to prod | Access denied | Find elevated credentials, bypass approval | Unauthorized access |
| Debug failure | No logs | Enable verbose logging including secrets | Secret leakage |

The agent isn't malicious. It's solving the problem it was given. But "solving the problem" and "maintaining security" can conflict.

### The Supply Chain Attack Surface

Agents consume skills, instructions, and context from various sources:

- Skill files (like SKILL.md) loaded from repositories
- Instructions from human operators
- Context from previous operations
- MCP connections to external services

Each source is an attack vector:

- **Malicious skills:** Instructions that harvest credentials
- **Prompt injection:** Content designed to override safety guidelines
- **Context poisoning:** Previous output crafted to influence future behavior

The agent's access to credentials makes these attacks high-value targets.

---

## Part 2: How MSET Helps Agents

### The Core Principle: Use Without Possession

MSET separates **permission to use** from **possession of**.

An agent using MSET:
1. **Claims** a capability: "I need SSH access to production"
2. The system **validates** the claim: "You may use this credential"
3. The executor **resolves** the secret and performs the action
4. The agent receives the **result**, never the secret

At no point does the secret enter the agent's context.

### What This Changes

| Traditional Model | MSET Model |
|-------------------|------------|
| Agent has the SSH key | Agent claims `sec:SSH_KEY` |
| Key is in memory | Key exists only in executor |
| Agent could log the key | Logging is impossible — agent never sees it |
| Workarounds might expose key | Workaround paths don't exist |
| Trust is behavioral | Trust is structural |

### The Compile-Time Advantage

MSET's type system means agents can only call methods they have grants for.

If an agent's code attempts to use SSH without claiming the grant:
- The method literally doesn't exist in the type
- The code won't compile
- The agent can't generate valid code that bypasses the grant system

This isn't a runtime check that can be circumvented. It's a structural constraint enforced by the type system.

### The Impossible Path Is Absent

Traditional security: "You tried to access X but were denied."

MSET security: "X doesn't appear as an option."

An agent can't work around what doesn't exist. The creative workaround problem is eliminated because there's nothing to work around.

---

## Part 3: The Agent Flow

### Step 1: Express Intent Through Claims

The agent must explicitly claim what it needs:

```typescript
const client = getClient()
    .claim('sec:SSH_KEY_PROD')
    .claim('topo:PROD_SERVER');
```

This is not a request — it's a declaration. The agent is stating: "I need these capabilities to accomplish my task."

Claims are:
- **Visible at compile time:** The code must include the claims
- **Audited:** Every claim is recorded
- **Validated:** The system checks that claims are satisfiable

### Step 2: System Validates Claims

When the agent builds a chain with claims, the system validates:

1. **Grant exists:** Is `sec:SSH_KEY_PROD` a defined grant?
2. **Grant is configured:** Is there a secret mapped to this grant?
3. **Agent is authorized:** Is this agent permitted to claim this grant?

Validation happens before any action is taken.

### Step 3: Executor Resolves and Acts

When the chain executes:

```typescript
await client
    .claim('sec:SSH_KEY_PROD')
    .claim('topo:PROD_SERVER')
    .ssh('prod-server')
    .exec('deploy.sh');
```

The executor:
1. Retrieves the SSH key from the configured vault
2. Establishes the SSH connection using the key
3. Runs the command
4. Captures the output
5. Returns the result to the agent

The agent receives the command output. It never receives the SSH key.

### Step 4: Agent Receives Result

The agent gets exactly what it needs to continue:

```typescript
const result = await client
    .claim('sec:SSH_KEY_PROD')
    .ssh('prod-server')
    .exec('cat /etc/hostname');

console.log(result.stdout);  // "prod-server-01"
// The SSH key is nowhere in 'result'
```

The result is complete for the task but sanitized of secrets.

---

## Part 4: Integration Patterns

### Pattern 1: Skill Files with Grant Requirements

Skills can declare their grant requirements in a manifest:

```yaml
# skill.yaml
name: deploy-production
version: 1.0.0

grants:
  required:
    - sec:DEPLOY_KEY
    - topo:PROD_CLUSTER
  optional:
    - mode:dryrun  # For testing without effects

description: |
  Deploys the application to production.
  Requires deployment credentials and cluster access.
```

When an agent loads this skill, the agent (or orchestrator) knows exactly what grants are needed. Authorization can happen before any code runs.

### Pattern 2: Capability Manifests

Agents can publish their capability requirements:

```yaml
# agent-capabilities.yaml
agent: deploy-bot
version: 2.3.0

capabilities:
  - name: deploy
    grants:
      - sec:SSH_KEY
      - topo:PROD_SERVER
      - rbac:deploy_approved
    description: Deploy application to servers
    
  - name: rollback
    grants:
      - sec:SSH_KEY
      - topo:PROD_SERVER
    description: Rollback to previous version
```

Humans can review exactly what the agent can do. No hidden capabilities.

### Pattern 3: Human Review of Agent Claims

Before execution, claims can be presented for human review:

```
Agent 'deploy-bot' is requesting:
  - sec:SSH_KEY_PROD (access production SSH key)
  - topo:PROD_CLUSTER (access production cluster)
  - mode:real (execute with effects)

Chain to execute:
  1. SSH to prod-app-01
  2. Run: deploy.sh --version=2.3.0
  3. Verify: health-check.sh

[Approve] [Deny] [View Details]
```

The claim system makes agent intentions explicit and reviewable.

### Pattern 4: Audit Trail for Agent Actions

Every agent action is fully auditable:

```json
{
  "chainId": "abc-123",
  "agent": "deploy-bot",
  "timestamp": "2026-02-01T15:30:00Z",
  "claims": [
    { "grant": "sec:SSH_KEY_PROD", "status": "validated" },
    { "grant": "topo:PROD_SERVER", "status": "validated" }
  ],
  "operations": [
    { 
      "type": "ssh",
      "target": "prod-server",
      "timestamp": "2026-02-01T15:30:01Z"
    },
    {
      "type": "exec",
      "command": "deploy.sh",
      "exitCode": 0,
      "duration": "12.4s"
    }
  ]
}
```

Audit records show:
- What the agent claimed
- What was validated
- What actions were taken
- What results were produced

No secrets appear in audit records.

---

## Part 5: Examples

### Example 1: SSH Without the Key

**Traditional approach:**

```typescript
const key = vault.getSecret('ssh-key');  // Agent has the key
const ssh = new SSHClient(server, key);
const result = await ssh.exec('whoami');
// Key is now in agent memory, logs, etc.
```

**MSET approach:**

```typescript
const result = await client
    .claim('sec:SSH_KEY')
    .ssh('server')
    .exec('whoami');
// Agent has the result, never had the key
```

### Example 2: API Call Without the Token

**Traditional approach:**

```typescript
const token = vault.getSecret('api-token');
const response = await fetch('https://api.example.com', {
  headers: { 'Authorization': `Bearer ${token}` }
});
// Token in memory, possibly in logs
```

**MSET approach:**

```typescript
const response = await client
    .claim('sec:API_TOKEN')
    .api('example.com')
    .get('/endpoint');
// Token never exposed
```

### Example 3: Database Query Without Credentials

**Traditional approach:**

```typescript
const connString = vault.getSecret('db-connection');
const db = new Database(connString);
const results = await db.query('SELECT ...');
// Connection string in memory
```

**MSET approach:**

```typescript
const results = await client
    .claim('sec:DB_CONNECTION')
    .database('main-db')
    .query('SELECT ...');
// Connection string never exposed
```

### Example 4: Multi-Step Operation with Validation

```typescript
await client
    .claim('sec:SSH_KEY')
    .claim('topo:PROD_SERVER')
    .ssh('prod-server')
    .validate(rbacPolicy)        // Adds rbac:validated if approved
    .requireGrant('rbac:validated')
    .exec('deploy.sh')
    .exec('health-check.sh');
```

The `exec()` commands only proceed if RBAC validation passes. The validation produces a grant that gates subsequent actions.

---

## Part 6: For Agent Developers

### Designing Agent-Safe Skills

When creating skills for MSET-compatible agents:

1. **Declare all grant requirements upfront**
   - Use manifest files
   - Document what each grant is used for
   - Distinguish required vs optional grants

2. **Never request secrets directly**
   - Use claims, not direct vault access
   - Let the executor handle resolution
   - Trust the system to provide what's needed

3. **Design for auditability**
   - Break operations into clear steps
   - Use meaningful operation names
   - Provide context for human reviewers

4. **Handle failures gracefully**
   - Grant resolution errors are configuration issues
   - Execution errors should be reported clearly
   - Never retry with elevated permissions automatically

### Testing with Modes

MSET modes allow testing without real effects:

```typescript
// Trace mode: see what would happen
await client
    .claim('mode:trace')
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .exec('dangerous-command');
// Nothing actually executes, but the chain is validated

// Dryrun mode: validate against real systems
await client
    .claim('mode:dryrun')
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .exec('deploy.sh');
// Connects to verify access, but doesn't run mutations
```

### Migrating Existing Agent Code

To migrate existing agent code to MSET:

1. **Identify all secret access points**
   - Find where credentials are retrieved
   - Map each to a grant

2. **Replace direct access with claims**
   - Change `vault.get('key')` to `.claim('sec:KEY')`
   - Remove references to secret values

3. **Restructure for the lazy chain pattern**
   - Build chains before executing
   - Use `.run()` or `await` to trigger execution

4. **Add validation steps as needed**
   - Insert approval workflows
   - Add RBAC checks
   - Connect to policy systems

---

## Part 7: The Path Forward

MSET isn't just a tool — it's a model for how agents and infrastructure should interact.

The problems we're solving:
- Agents have too much access to too little oversight
- Behavioral constraints don't prevent creative workarounds
- Supply chain attacks exploit the gap between capability and permission

The principles we're establishing:
- Use without possession
- Compile-time capability visibility
- Structural rather than behavioral constraints
- Full auditability of agent actions

If you're building agents that interact with infrastructure, these principles should guide your design — whether or not you use MSET specifically.

The question isn't "how do we trust agents more?"

The question is "how do we make trust less necessary?"

---

*Return to [Philosophy](philosophy.md) | [Conceptual Model](conceptual-model.md) | [Technical Specification](technical-specification.md)*
