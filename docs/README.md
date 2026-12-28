# Repository Engineering Notes

This documentation is an Aura Ecosystem-maintained engineering overlay for this repository. It does not replace upstream Claude Code documentation, modify upstream implementation behavior, or claim ownership of Anthropic code.

## Documents

- [Repository audit — 2026-12-29](audits/repository-audit-2026-12-29.md): repository inventory, security/workflow observations, evidence, limitations, and prioritized remediation.
- [Multi-agent platform architecture](architecture/multi-agent-platform.md): a proposed provider-neutral architecture for connecting Claude Code, Codex, Gemini, and LMLM to governed repository workflows.

## Status vocabulary

- **Observed** — directly supported by the checked repository tree or file contents.
- **Inferred** — a likely consequence that needs runtime or owner-side confirmation.
- **Proposed** — a future design; not implemented by this documentation change.
- **Unverified** — requires credentials, runtime execution, CI results, or an administrative GitHub permission not available during the audit.

These notes are scoped to the repository revision identified in the audit. Re-run the audit when the default branch changes.
