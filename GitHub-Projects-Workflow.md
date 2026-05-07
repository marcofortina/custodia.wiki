# GitHub Projects Workflow

Use GitHub Projects for active planning and issue/PR tracking, not for long-form documentation.

## Recommended project

Create one main Project:

```text
Custodia Roadmap
```

## Custom fields

| Field | Suggested values |
| --- | --- |
| Area | core-server, signer, admin-cli, client-cli, packaging, docs, security, web-console, sdk, testing, release |
| Type | feature, bug, hardening, docs, refactor, test, packaging, release |
| Phase | backlog, planned, in-progress, review, blocked, done |
| Priority | P0, P1, P2, P3 |
| Target | 0.1.0, 0.2.0, 1.0.0, post-1.0 |
| Mode | lite, full, both |
| Risk | low, medium, high, security-critical |

## Views

- Triage
- Release 0.1.0
- Security & Hardening
- Packaging & Install
- Docs
- Roadmap

## Wiki migration items

Track Wiki/doc cleanup as Project issues:

- Move phase closure docs to Wiki.
- Add Wiki development history index.
- Add Wiki roadmap page.
- Clean repo docs after moving project ledger.
- Audit README/doc links.

## Rule

Projects track work. Wiki stores narrative project context. Repository `docs/` stores versioned product documentation.
