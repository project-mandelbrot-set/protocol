# MSET Technical Specification

*Detailed semantics for grants, claims, execution, and extensibility. This document is for implementers.*

---

## Part 1: Grant System

### Grant String Format

Grants are typed strings with a specific format:

```
namespace:identifier
```

**Namespace:** A category prefix that groups related grants. Uses lowercase letters followed by a colon.

**Identifier:** The specific grant within the namespace. Typically uppercase with underscores.

**Examples:**
- `sec:SSH_KEY_PROD`
- `topo:PRODUCTION_CLUSTER`
- `mode:real`
- `rbac:deploy_approved`

### Reserved Namespaces

The following namespaces are reserved by MSET:

| Namespace | Purpose | Examples |
|-----------|---------|----------|
| `sec:` | Secrets and credentials | `sec:SSH_KEY`, `sec:API_TOKEN` |
| `topo:` | Topology and navigation | `topo:PROD_SERVER`, `topo:STAGING_DB` |
| `mode:` | Execution modes | `mode:trace`, `mode:real` |
| `rbac:` | Role-based access validations | `rbac:validated`, `rbac:approved` |
| `sys:` | System-level grants | `sys:unsafe`, `sys:admin` |

### Custom Namespaces

Organizations may define custom namespaces for domain-specific needs:

```
k8s:DEPLOY_AUTHORITY
aws:S3_WRITE
github:ACTIONS_TRIGGER
```

Custom namespaces should:
- Use lowercase letters only
- Be organizational acronyms or domain names
- Document their meaning in the profile or configuration

### Grant Hierarchy

Grants can have hierarchical relationships:

```
sec:*                 # All secret grants
sec:PROD:*            # All production secret grants
sec:PROD:SSH_KEY      # Specific production SSH key
```

The double-colon (`:`) within an identifier creates hierarchy. Wildcards (`*`) match within a level.

### Compound Grants

Multiple grants can be required together:

```typescript
.claim('sec:SSH_KEY', 'topo:PROD_SERVER')  // Both required
```

Or expressed individually:

```typescript
.claim('sec:SSH_KEY')
.claim('topo:PROD_SERVER')
```

The effect is the same: both grants must be satisfiable for the chain to execute.

---

## Part 2: Claim Semantics

### What a Claim Does

A claim has three distinct effects:

**1. Compile-Time Effect**

The claim adds the specified grant to the type's grant set. Methods that require this grant become visible in the type.

```typescript
// Before claim: ssh() method doesn't exist on this type
const client = mset().morph(AttachCapability).attach(SSHService);

// After claim: ssh() method appears
const withGrant = client.claim('sec:SSH_KEY');
withGrant.ssh('server');  // Now visible and callable
```

**2. Runtime Effect**

At execution time, the system validates that the claimed grant is resolvable:
- For `sec:` grants: the secret exists in the configured vault
- For `topo:` grants: the navigation target is reachable
- For `mode:` grants: the mode is permitted for this context
- For `rbac:` grants: the validation has passed

If validation fails, execution throws with a specific error identifying the unsatisfied grant.

**3. Audit Effect**

Every claim is recorded in the audit trail:
- What was claimed
- When it was claimed
- What chain it was part of
- Whether validation succeeded

### Claim vs Require

A **claim** is an expression: "I need this."

A **require** is a condition: "I won't proceed without this."

In MSET, claims serve both purposes:
- In code, a claim expresses need
- At runtime, a claim becomes a requirement

The distinction matters for tooling. Static analysis can see all claims without executing code. Runtime sees only the claims that were actually reached.

### Claim Chaining

Claims accumulate through the chain:

```typescript
client
    .claim('sec:SSH_KEY')
    .claim('topo:PROD_SERVER')
    .ssh('prod')
    .claim('rbac:validated')
    .exec('deploy.sh')
```

Each claim adds to the grant set. Methods become available as their requirements are satisfied.

### Failed Claims

**Compile-time failure:** If you try to call a method without the required grants, the code doesn't compile. The method doesn't exist on the type.

**Runtime failure:** If a claimed grant cannot be resolved (secret doesn't exist, topology unreachable), execution throws:

```
GrantResolutionError: Cannot resolve 'sec:SSH_KEY_PROD'
  - Grant was claimed at: client.claim('sec:SSH_KEY_PROD')
  - Resolution attempted at: executor.resolve()
  - Vault configuration: azure-keyvault/prod
  - Reason: Secret not found
```

The error message provides full provenance for debugging.

### Claim Validation Hooks

Custom validation can be injected at claim time:

```typescript
const validated = client
    .claim('sec:SSH_KEY')
    .validate(async (grants) => {
        // Custom validation logic
        const approved = await rbacService.check(grants);
        if (approved) {
            return grants.add('rbac:validated');
        }
        throw new ValidationError('RBAC check failed');
    });
```

Validation hooks:
- Receive the current grant set
- May add grants (producing new capabilities)
- May throw to halt execution
- Are recorded in the audit trail

---

## Part 3: The Lazy Chain Pattern

### Chain Construction Without Execution

MSET chains are constructed without execution:

```typescript
const plan = client
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .exec('deploy.sh');

// Nothing has executed yet. 'plan' is a description.
```

The chain is a **plan**, not an action. It describes what will happen, but hasn't done it.

### The Plan/Execute Split

Execution is triggered explicitly:

```typescript
// Construct the plan
const plan = client
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .exec('deploy.sh');

// Trigger execution
const result = await plan.run();
```

The split between construction and execution enables:
- Inspection of the plan before running
- Insertion of approval steps
- Policy checks on the planned actions
- Retry logic without reconstruction

### Validation as Chain Extension

Validation steps can be inserted into the chain:

```typescript
const plan = client
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .validate(rbacPolicy)      // Inserts validation
    .exec('deploy.sh');
```

The validation is part of the chain definition. When the chain runs, validation executes at that point in the sequence.

### Grant Production from Validation

Validation can produce grants:

```typescript
const rbacPolicy = {
    check: async (context) => {
        const approved = await getRBACApproval(context);
        if (!approved) throw new ValidationError();
        return ['rbac:validated'];  // Produces this grant
    }
};

const plan = client
    .claim('sec:SSH_KEY')
    .validate(rbacPolicy)      // If passes, adds rbac:validated
    .requireGrant('rbac:validated')  // exec depends on this
    .exec('deploy.sh');
```

This pattern enables:
- Conditional capabilities based on validation
- Runtime grant acquisition
- Policy-as-code integration

### Thenable Composition

Chains are thenable (implement `.then()`):

```typescript
await client
    .claim('sec:SSH_KEY')
    .ssh('prod-server')
    .exec('deploy.sh');
```

Using `await` triggers execution. The chain resolves to its final result.

Chains can also be composed:

```typescript
const setup = client.claim('sec:SSH_KEY').ssh('server');
const deploy = setup.exec('deploy.sh');
const verify = setup.exec('verify.sh');

await Promise.all([deploy, verify]);
```

---

## Part 4: Execution Model

### The Executor's Role

The **Executor** is the only component that touches reality.

The executor:
1. Receives the constructed chain
2. Validates all claims are resolvable
3. Resolves secrets from configured vaults
4. Performs actual operations (SSH, API calls, commands)
5. Captures results
6. Records everything to the audit trail
7. Returns results (never secrets)

### Secret Resolution

Secrets are resolved **at the last possible moment**.

```typescript
client
    .claim('sec:SSH_KEY')  // Claim is recorded
    .ssh('server')          // SSH target is recorded
    .exec('command');       // Execution triggers resolution
```

At the `exec()` step:
1. Executor sees SSH_KEY is required
2. Executor queries configured vault
3. Vault returns secret (to executor, not to caller)
4. Executor uses secret to establish SSH
5. Command runs
6. Result returns (secret is never exposed)

The calling code never sees the secret. It exists only within the secure perimeter of the executor.

### Topology Navigation

Topology grants (`topo:`) control what the executor can reach:

```typescript
.claim('topo:PROD_SERVER_01')
.ssh('prod-01')  // Uses the topology grant
```

The topology service maps grant names to actual addresses. The caller works with logical names; the executor resolves to physical targets.

This abstraction:
- Decouples code from infrastructure
- Enables environment-switching without code changes
- Makes topology changes auditable

### Result Capture

The executor captures operation results:

```typescript
const result = await client
    .claim('sec:SSH_KEY')
    .ssh('server')
    .exec('whoami');

// result contains stdout, stderr, exit code
// result does NOT contain the SSH key
```

Results include:
- Standard output
- Standard error
- Exit codes / status
- Timing information
- Any structured response data

Results explicitly exclude:
- Secrets used during execution
- Internal connection details
- Credentials in any form

### Error Propagation

When operations fail, errors include full context:

```typescript
ExecutionError: Command failed with exit code 1
  Chain: claim(sec:SSH_KEY) → ssh(prod-01) → exec(deploy.sh)
  Step failed: exec(deploy.sh)
  Exit code: 1
  Stderr: "Permission denied: /opt/deploy/..."
  Duration: 847ms
  Audit ID: abc123
```

Errors are:
- Specific (which step failed)
- Contextual (what was the chain)
- Traceable (audit ID for investigation)
- Sanitized (no secrets in error messages)

---

## Part 5: Audit Trail

### What Gets Recorded

Every significant action is recorded:

| Category | What's Recorded | When |
|----------|-----------------|------|
| Claims | Grant claimed, timestamp, chain position | At claim |
| Validations | Policy checked, result, grants produced | At validation |
| Execution | Operation performed, result, duration | At execution |
| Failures | Error type, message, chain state | At failure |

### Audit Record Structure

Each audit record contains:

```typescript
interface AuditRecord {
  id: string;              // Unique identifier
  timestamp: Date;         // When recorded
  chainId: string;         // Which chain this belongs to
  type: 'claim' | 'validate' | 'execute' | 'fail';
  
  // For claims:
  grants?: string[];       // What was claimed
  
  // For validations:
  policy?: string;         // What policy was checked
  passed?: boolean;        // Did it pass
  grantsProduced?: string[]; // What grants were added
  
  // For executions:
  operation?: string;      // What was executed
  target?: string;         // Where (logical name, not address)
  duration?: number;       // How long in ms
  result?: object;         // Sanitized result summary
  
  // For failures:
  error?: string;          // Error message
  errorType?: string;      // Error classification
  chainState?: object;     // Chain state at failure
}
```

### Auditing Unsafe Operations

When `.unsafe` is used, the audit trail records:

```typescript
{
  type: 'unsafe',
  operation: 'directSecretAccess',
  grant: 'sec:SSH_KEY',
  lineNumber: 47,
  fileName: 'deploy.ts',
  justification: null  // Or provided reason if given
}
```

Unsafe operations are:
- Always recorded
- Flagged for review
- Included in compliance reports
- Potentially triggering alerts

### Audit Retention

Audit records are:
- Immutable once written
- Retained according to configured policy
- Exportable in standard formats
- Searchable by chain, grant, time, or operation

---

## Part 6: Error Model

### Error Categories

MSET defines three categories of error:

**1. Compile-Time Absence**

Not an error per se — the capability simply doesn't exist on the type.

```typescript
const client = mset().morph(AttachCapability);
client.ssh('server');  // Compile error: ssh doesn't exist
```

This is the "button not present" scenario. The developer knows immediately, before any code runs.

**2. Runtime Validation Failure**

The grant was claimed but cannot be resolved:

```typescript
const plan = client.claim('sec:NONEXISTENT_KEY');
await plan.run();  // Throws GrantResolutionError
```

This indicates a mismatch between the model and reality. The code is structurally correct but the configuration is wrong.

**3. Execution Failure**

The grant resolved, but the operation failed:

```typescript
await client
    .claim('sec:SSH_KEY')
    .ssh('server')
    .exec('bad-command');  // Throws ExecutionError if command fails
```

This is a "reality" failure — the operation was attempted and something went wrong.

### Recovery Patterns

**For validation failures:**
- Check configuration
- Verify secrets exist in vault
- Ensure topology is correctly defined
- Review grant naming

**For execution failures:**
- Retry with backoff for transient failures
- Escalate for permission failures
- Log and investigate for unexpected failures

```typescript
try {
    await plan.run();
} catch (e) {
    if (e instanceof GrantResolutionError) {
        // Configuration problem
        reportMisconfiguration(e);
    } else if (e instanceof ExecutionError) {
        if (e.isRetryable) {
            await delay(1000);
            await plan.run();
        } else {
            reportFailure(e);
        }
    }
}
```

### The .unsafe Escape Hatch

For situations where the capability system must be bypassed:

```typescript
const secret = await client.unsafe.getSecret('sec:SSH_KEY');
```

Using `.unsafe`:
1. Bypasses compile-time checks
2. Still validates at runtime
3. Records in audit with special flag
4. May trigger linter warnings
5. May require justification in strict modes

`.unsafe` is intentionally awkward. It should be visually obvious and require extra typing.

---

## Part 7: Extensibility

### Creating New Grant Types

New grant types are created by defining a namespace and documentation:

```typescript
// Define a custom grant namespace
const k8sGrants = defineGrantNamespace({
  prefix: 'k8s',
  description: 'Kubernetes deployment permissions',
  grants: {
    DEPLOY_PROD: 'Permission to deploy to production namespace',
    DEPLOY_STAGING: 'Permission to deploy to staging namespace',
    ADMIN: 'Full cluster administration access'
  }
});

// Use in code
client.claim('k8s:DEPLOY_PROD');
```

### Creating New Services

Services extend the client with new APIs:

```typescript
const MyService = {
  name: 'MyService',
  
  // What grants are required to use this service
  requiredGrants: ['sec:MY_SECRET'],
  
  // The attach function
  attach: (client) => ({
    myMethod: async (arg: string) => {
      // Access client's capabilities
      const secret = await client.resolveGrant('sec:MY_SECRET');
      // Use secret without exposing it
      return client.executor.run(/* ... */);
    }
  })
};
```

Services:
- Declare their grant requirements
- Receive the client at attach time
- Return an API object that's merged into the client
- Can access client capabilities through the closure

### Creating Profiles

Profiles bundle services and configuration:

```typescript
const MyProfile = defineProfile({
  name: 'MyProfile',
  
  // Services to attach
  services: [
    SecretService,
    TopologyService,
    ExecutorService,
    MyCustomService
  ],
  
  // Default configuration
  config: {
    vaultProvider: 'azure-keyvault',
    logLevel: 'info'
  },
  
  // Grant requirements for the profile itself
  requiredGrants: ['sec:PROFILE_ACCESS']
});
```

### Integration with External Systems

MSET integrates with external policy systems through validation hooks:

**OPA Integration:**
```typescript
const opaValidator = createOPAValidator({
  endpoint: 'http://opa:8181',
  policy: 'mset/allow'
});

client.validate(opaValidator);
```

**Sentinel Integration:**
```typescript
const sentinelValidator = createSentinelValidator({
  workspace: 'my-workspace',
  rules: ['mset-access-policy']
});

client.validate(sentinelValidator);
```

**Custom RBAC:**
```typescript
const rbacValidator = {
  check: async (grants, context) => {
    const approved = await myRBACSystem.check(
      context.user,
      grants,
      context.action
    );
    return approved ? ['rbac:validated'] : throw new ValidationError();
  }
};

client.validate(rbacValidator);
```

---

## Part 8: Implementation Notes

### Type System Requirements

MSET relies on advanced type system features:
- Generic types with constraints
- Conditional types
- Template literal types
- Type inference in chained methods

The reference implementation uses TypeScript, which supports all required features.

### Performance Considerations

**Chain construction** is lightweight — it builds a data structure without execution.

**Grant resolution** happens once per execution, not per claim.

**Audit recording** is async and non-blocking for the main execution path.

**Secret caching** is dependent on vault configuration, not MSET itself.

### Security Boundaries

The executor is the trust boundary. Code outside the executor cannot:
- Access resolved secrets
- Bypass validation
- Modify audit records
- Execute without going through the executor

The executor itself should run in a secure context with minimal attack surface.

---

*Continue to [Agent Integration Guide](agent-integration.md) for agent-specific guidance.*
