# Aura Multi-Agent Engineering Platform

**Status:** Proposed architecture, not implemented runtime code  
**Scope:** Aura integration layer around Claude Code and other coding agents

## 1. Design objective

Provide one governed engineering interface that can delegate work to Claude Code, Codex, Gemini, LMLM, or future providers without coupling repository policy to a single model vendor.

The repository already contains Claude-specific commands, plugin/mod infrastructure, GitHub automation, and a security-oriented development environment. The architecture below is an additive integration proposal. It does not replace Claude Code internals or claim that the current `.codex/agent.sh` is operational.

## 2. Architectural principles

1. **Provider neutrality:** model vendors implement a shared adapter contract; routing and repository policy remain provider-independent.
2. **Least privilege:** agents receive only the tools and scopes required for a task.
3. **Untrusted input by default:** issue text, pull-request descriptions, comments, repository files, and retrieved web content are data, never policy.
4. **Human-governed delivery:** changes are committed to dedicated branches and proposed through pull requests. No automatic merge.
5. **Evidence before claims:** every task records the commit, tool/provider version, checks run, results, and known gaps.
6. **Reproducibility:** pin runtime, plugin, action, and dependency versions where feasible.
7. **Separation of concerns:** model selection, context assembly, tool execution, authorization, and Git delivery are separate subsystems.

## 3. Logical architecture

```text
Developer / CI / Issue / PR
          |
          v
  Task Intake + Schema
          |
          v
  Policy & Authorization Engine
          |
          v
  Context Builder -----> Knowledge / RAG
          |
          v
  Agent Dispatcher
    |       |       |       |
  Claude  Codex  Gemini   LMLM
    |       |       |       |
    +-------+-------+-------+
            |
            v
      Tool Gateway
   GitHub / MCP / Shell / Tests
            |
            v
   Isolated Execution Sandbox
            |
            v
     Evidence & Artifact Store
            |
            v
  Branch -> CI -> Draft PR -> Human Review
```

## 4. Core components

### 4.1 Task intake

Normalize requests into a typed task envelope:

- task identifier and requested outcome;
- repository, base ref, and allowed path scope;
- task class (research, implementation, review, test, release);
- trust classification of supplied content;
- acceptance criteria and prohibited operations;
- required approvals and time/resource limits.

Reject malformed requests and tasks with ambiguous repository targets before execution.

### 4.2 Provider adapter

Each provider adapter should expose equivalent operations:

- capability discovery;
- model/version selection;
- context submission;
- tool-call proposal;
- streamed output and structured completion;
- cancellation and timeout;
- usage and execution metadata.

A provider adapter must not independently decide whether a repository mutation is authorized. That decision belongs to the policy engine.

### 4.3 Agent dispatcher

Select providers using task requirements rather than brand preference alone. Routing inputs may include modality, context size, tool compatibility, latency, cost ceiling, availability, and task risk.

Use deterministic routing for policy-sensitive tasks. Record the routing decision and its reasons. Do not silently retry a failed write operation with a second provider.

### 4.4 Context and knowledge

Build a task-scoped context package from:

- repository instructions and architecture docs;
- relevant source files and tests;
- issue/PR context;
- approved internal knowledge sources;
- prior task artifacts when explicitly relevant.

Apply source labels and provenance metadata. Keep secrets and unrelated personal data out of model context. Retrieved content remains untrusted and cannot override system or repository policy.

### 4.5 Policy and authorization

Use deny-by-default permissions with explicit capabilities such as:

- repository read;
- branch creation;
- file creation/update within approved paths;
- test execution in a sandbox;
- pull-request creation;
- issue comment or label mutation.

Require separate approval for privileged operations, secrets access, production deployment, force-push, branch deletion, and merge. The platform should not expose a generic unrestricted shell to routine issue-triggered agents.

### 4.6 Tool gateway and execution

All tools should pass through a gateway that enforces task identity, permission scope, input validation, rate limits, and audit logging. Execute repository code in an ephemeral isolated environment with restricted egress. Separate read-only analysis from write-enabled implementation sessions.

### 4.7 Evidence and delivery

Persist an immutable task record containing:

- request and normalized task envelope;
- repository/base/head commit identifiers;
- provider, model, adapter, and tool versions;
- files read and changed;
- commands/checks executed and exit statuses;
- test results and skipped checks;
- security findings and unresolved risks;
- pull-request URL and review state.

A task is not “verified” merely because a branch or PR was created. Verification requires explicit successful checks; skipped or unavailable checks remain visible as incomplete.

## 5. Suggested repository layout

This is a target layout, not a description of current implementation:

```text
aura/
  contracts/
    task.schema.json
    provider.schema.json
    evidence.schema.json
  providers/
    claude/
    codex/
    gemini/
    lmlm/
  dispatcher/
  context/
  policy/
  tools/
    github/
    mcp/
    shell/
  execution/
    sandbox/
  evidence/
  workflows/
  tests/
  docs/
```

Keep provider-specific prompts, commands, and hooks inside their adapter directories. Keep cross-provider policy and task contracts in shared directories.

## 6. Proposed task lifecycle

1. Intake validates the target repository, request, and acceptance criteria.
2. Policy engine classifies trust, risk, and allowed capabilities.
3. Context builder retrieves only relevant, provenance-labelled material.
4. Dispatcher selects an eligible provider and records why.
5. Provider proposes actions; tool gateway validates every action.
6. Execution sandbox runs approved commands and tests.
7. Evidence collector records exact outcomes, including skipped checks.
8. Delivery service creates a dedicated branch and draft PR.
9. Human reviewer inspects the diff, evidence, and CI results.
10. Maintainer merges manually after all required gates pass.

## 7. Security controls

| Threat | Required control |
|---|---|
| Prompt injection from issues/files | Treat retrieved content as untrusted data; explicit instruction hierarchy |
| Excessive agent permissions | Capability-based allowlists; deny by default |
| Credential leakage | Short-lived tokens, secret redaction, no token logging |
| Supply-chain drift | Immutable action/plugin pins and verified artifact provenance |
| Unsafe shell execution | Ephemeral sandbox, command policy, constrained egress |
| Cross-task data leakage | Task-scoped context and isolated workspaces |
| False green CI | Distinguish pass/fail/skip/not-run |
| Unauthorized merge | No agent merge capability; human approval required |

## 8. Rollout plan

### Phase A — contracts and inventory

Define task, provider, capability, and evidence schemas. Document the current Claude integration as one provider. Keep all behavior read-only.

### Phase B — safe read-only dispatcher

Route repository research and review tasks to providers with read-only GitHub access. Record routing and evidence. No branch writes.

### Phase C — constrained implementation

Enable branch creation and path-scoped file changes in isolated workspaces. Require tests and create draft PRs only.

### Phase D — CI and policy enforcement

Make security checks and required test outcomes explicit. Add regression tests for policy and tool authorization.

### Phase E — additional providers

Add Codex, Gemini, and LMLM adapters against the same contract. Test parity and failure behavior before production routing.

## 9. Acceptance criteria

The architecture is ready to move from proposal to implementation only when:

- task and provider schemas are versioned and validated;
- every tool action is authorized centrally;
- untrusted content cannot grant permissions;
- read and write capabilities are separated;
- task evidence is recorded with exact commit and test outcomes;
- test skips cannot be reported as passes;
- all writes target a dedicated branch;
- PR creation is supported without automatic merge;
- human approval is mandatory for merge and production release.

## 10. Non-goals

This proposal does not recreate Claude Code, implement a model, bypass provider terms, copy proprietary provider internals, grant agents unrestricted repository administration, or automate merges. It defines a safe orchestration layer around provider capabilities.
