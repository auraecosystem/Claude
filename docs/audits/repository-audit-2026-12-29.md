# Repository Forensic Audit

**Audit date:** 2026-12-29  
**Repository:** `auraecosystem/Claude`  
**Audited branch:** `add-code-review-plugin`  
**Audited commit:** `1671e4aca091263d7b089a30f54ddb1fcbfd7330`  
**Default branch at audit time:** `add-code-review-plugin`  
**Audit type:** remote, read-only source and metadata inspection

## Executive summary

This repository is a large Claude Code source/configuration tree with a small set of Aura-facing integration points. It is not a clean, standalone multi-provider agent platform yet. The most valuable existing assets are its Claude Code plugin/mod structure, extensive TypeScript implementation and tests, GitHub issue automation, egress controls, and workflow-hardening checker.

The safest near-term path is to preserve the upstream-derived implementation and add a clearly separated Aura engineering layer around it: documented provider adapters, task routing, policy enforcement, isolated execution, and evidence-backed delivery. Do not rebrand, relicense, or imply that Anthropic-owned code is Aura-authored.

## 1. Repository inventory

The recursive Git tree at the audited commit contained:

| Measure | Observed |
|---|---:|
| Tree entries | 4,824 |
| File blobs | 3,462 |
| Directories | 1,362 |
| TypeScript files | 3,327 |
| TSX files | 25 |
| JSON files | 24 |
| Markdown files | 24 |
| YAML/YML files | 21 |

Top-level concentration:

- `mods/`: 3,370 files — the dominant implementation area.
- `.github/`: workflow automation, issue templates, egress policy, and a Python hardening checker.
- `.claude/`: three slash-command documents.
- `.claude-plugin/`: a marketplace manifest.
- `.devcontainer/`: Dockerfile, devcontainer configuration, and firewall initialization.
- `.codex/`: an `agent.sh` file of one byte; this is not evidence of a working Codex adapter.
- `examples/`: cloud gateway, hooks, MDM, and settings examples.
- `scripts/` and `Script/`: GitHub CLI wrappers, issue automation, bootstrap, and Windows devcontainer support.

Notable large artifacts include `CHANGELOG.md` (~1.6 MB), `mods/types/claude-code.d.ts` (~1.0 MB), and `demo.gif` (~11 MB). The repository is source-heavy and TypeScript-dominant; there is no root `package.json` or root-level unified package manifest at the audited revision.

## 2. Provenance, licensing, and identity

**Observed:** the root README describes Claude Code and points to Anthropic's official documentation. The marketplace manifest names Anthropic as owner and references `anthropics/claude-plugins-official`. `LICENSE.md` states: “© Anthropic PBC. All rights reserved,” and makes use subject to Anthropic's Commercial Terms of Service.

**Implication:** treat the repository's existing Claude Code implementation and related assets as upstream/proprietary material governed by the stated terms. This audit does not determine the full legal chain of custody or grant additional rights. Do not replace the licence, remove notices, imply Aura owns the Claude Code product, or redistribute modified material without confirming the applicable terms.

**Recommendation:** keep Aura-specific integrations in clearly named additive directories and maintain source/provenance notices for every imported or adapted component.

## 3. Existing architecture

### Claude Code and plugin layer

- `.claude-plugin/marketplace.json` defines a marketplace with 11 plugin entries, sourced from the official Anthropic plugins repository.
- `mods/` contains seven documented built-in mods: `agents-md`, `diff`, `easel`, `hipaa-default`, `privacy`, `sec-default`, and `telemetry`.
- Each mod is organized around plugin metadata, hooks, TypeScript implementation, types, and tests.
- `mods/README.md` documents the mod contract and a Claude-native test command.

### Developer environment

- `.devcontainer/devcontainer.json` uses a Node 20 Dockerfile and a non-root `node` user.
- The devcontainer grants `NET_ADMIN` and `NET_RAW`, then invokes a privileged firewall initializer at startup.
- `.devcontainer/Dockerfile` installs a number of system tools and installs Claude Code with a configurable version argument whose default is `latest`.

### Automation

- `.github/workflows/` includes Claude issue triage, issue deduplication, mention-triggered Claude, issue lifecycle automation, mod tests, and workflow hardening.
- `scripts/gh.sh` wraps a limited set of GitHub CLI subcommands and flags.
- `.github/egress-firewall.yaml` sets `mode: enforce` and enumerates required network hosts.
- `.github/scripts/check_workflow_hardening.py` checks selected properties of Claude-invoking workflows.

## 4. Security findings

### S1 — Workflow-hardening push trigger does not match the default branch

**Observed:** `.github/workflows/workflow-hardening.yml` runs on pull requests and pushes to `main`. The repository default branch at the audited revision is `add-code-review-plugin`.

**Risk:** pushes directly to the configured default branch will not trigger this workflow unless that branch is renamed or the trigger is updated. Pull-request runs remain configured.

**Recommendation:** use the repository's actual default branch in the push filter, or use a deliberate branch strategy that makes the mismatch intentional. Add a lightweight configuration test so the trigger cannot silently drift again.

### S2 — Hardening checker has a documented detection boundary

**Observed:** `CLAUDE.md` explicitly says the checker detects Claude Code actions and the federation-rule marker, but cannot see a job that calls Claude another way.

**Risk:** alternate wrappers, indirect scripts, reusable workflows, or future invocation patterns may escape the current detection logic.

**Recommendation:** expand detection in stages: inspect local action metadata, reusable workflow references, shell/script entrypoints, and known Claude SDK packages. Keep a manual review requirement for any new execution path. Avoid claiming complete detection.

### S3 — Non-write user triggering expands the trust boundary

**Observed:** Claude issue triage and deduplication workflows configure `allowed_non_write_users: "*"`. A separate workflow comments when this setting is introduced or modified. The Claude commands and workflows also constrain tools and use automatic permission mode.

**Risk:** allowing users without write access to trigger an agent increases exposure to prompt injection, untrusted issue content, and unintended tool actions.

**Recommendation:** retain only if the use case requires it. Keep read-only data access separate from write-capable operations, require explicit authorization for mutations, and test fork/untrusted-content cases.

### S4 — Mutable dependency channels reduce reproducibility

**Observed:** marketplace plugin sources reference upstream `main`; the devcontainer's Claude Code version defaults to `latest`; Docker build-time external downloads are not all accompanied by repository-local checksum verification.

**Risk:** identical commits may resolve to different tool/plugin versions over time.

**Recommendation:** pin upstream plugin refs to reviewed commit SHAs, use explicit Claude Code versions for reproducible builds, verify downloaded artifacts where supported, and document the update cadence.

### S5 — Runtime mod tests can be skipped

**Observed:** `.github/workflows/mod-tests.yml` typechecks the mods, then checks whether `claude plugin test` is available. If it is not, the test step exits successfully with a skip message.

**Risk:** a green workflow can mean TypeScript checks passed while runtime mod tests were not executed.

**Recommendation:** expose the runtime-test outcome explicitly (executed/skipped), record the Claude Code version, and use a pinned test-capable version for required CI. Do not treat a skip as equivalent to a pass.

### S6 — Branch governance is not confirmed

**Observed:** the branch listing reported the default branch as not protected. The connector could not read branch-protection settings because the GitHub integration lacks the required administration permission.

**Risk:** the absence of reported protection and unavailable policy inspection means required checks, review requirements, and force-push restrictions are not established by this audit.

**Recommendation:** an owner with repository administration access should confirm rulesets/branch protection and require successful checks plus review before merge. This audit did not change repository settings.

## 5. Workflow and automation review

| Component | Observed behavior | Follow-up |
|---|---|---|
| `workflow-hardening.yml` | Pull-request + `main` push triggers; runs Python checker | Align push branch with default branch |
| `mod-tests.yml` | TypeScript check; Claude-native tests may skip if CLI lacks command | Make skip state explicit and pin runtime |
| `claude.yml` | Mention-triggered Claude workflow; firewall runner; OIDC federation; limited permissions | Validate fork, untrusted-comment, and tool permission boundaries |
| `claude-issue-triage.yml` | Claude triage with OIDC and restricted tools | Reassess `allowed_non_write_users` |
| `claude-dedupe-issues.yml` | Claude dedupe plus optional Statsig event logging | Ensure telemetry failure cannot mask core job outcome |
| `non-write-users-check.yml` | PR comment when a workflow changes `allowed_non_write_users` | Consider failing required policy check rather than comment-only warning |
| `scripts/gh.sh` | Restricts subcommands and flags and scopes commands to a repository | Add unit tests for accepted/rejected argument matrices |

## 6. Quality and maintainability observations

1. **No root package manifest:** this is not a conventional root Node package. Test and build instructions are distributed across the mod documentation and workflows.
2. **Test organization is substantial:** the tree includes mod-specific test suites and fixtures; the presence of tests is not proof they were executed in this audit.
3. **Codex integration is a placeholder:** `.codex/agent.sh` is one byte and should not be described as a functional adapter until implemented and tested.
4. **Documentation inconsistency:** `README.md` correctly marks npm installation deprecated, while `plugins/README.md` still recommends global npm installation as its primary setup step.
5. **Potentially expensive repository operations:** large generated declarations and changelog artifacts merit explicit update/ownership rules to avoid noisy diffs.

## 7. Recommended remediation order

### P0 — before expanding automation

- Resolve the default-branch workflow trigger mismatch.
- Confirm repository rulesets/branch protection with an admin-capable session.
- Confirm licensing/provenance boundaries for all existing and future Aura-specific changes.
- Make CI test skips visible and non-ambiguous.

### P1 — reliability and security

- Add regression tests for `scripts/gh.sh`.
- Extend workflow-hardening coverage to reusable workflows and local action invocation paths.
- Review non-write user access and prompt-injection boundaries.
- Pin mutable plugin and devcontainer dependencies where practical.

### P2 — platform architecture

- Add a provider-neutral agent adapter contract.
- Separate model routing from tools and policy enforcement.
- Add task/run records, evidence capture, and reproducible execution metadata.
- Integrate repository delivery through test-gated branches and pull requests.

## 8. Audit limitations

This was a remote, read-only inspection of repository metadata, the recursive Git tree, and selected high-impact files. It was not a local clone, full source-code review, dependency audit, secret scan, container build, test run, or live workflow execution. The audit did not inspect private repository settings, secrets, organization policies, all 3,462 blobs, every branch, or every historical commit.

Branch protection could not be read with the connected GitHub integration. Workflow run status and test execution were not independently established. Findings are therefore scoped to the evidence listed above and should be validated by maintainers before high-impact decisions.
