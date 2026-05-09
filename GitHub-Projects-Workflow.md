# GitHub Projects Workflow

Use GitHub Projects for active planning and issue/PR tracking, not for long-form documentation.

Projects answer one question: **what should happen next?**

The Wiki stores narrative project context and history. Repository `docs/` stores versioned product documentation that ships with the code.

## Main project

Create one main Project:

```text
Custodia Roadmap
```

Do not create one Project per phase. Phases are planning programs, not separate work queues.

## Visibility and permissions

Use public visibility for the open-source roadmap once the initial setup is complete.

Public visibility is for read-only roadmap transparency. Do not grant write or admin access to external users unless they are trusted contributors or maintainers. Contributors should open issues and pull requests; maintainers should update Project fields, priorities, targets and status.

## Core rule

Every Project item must be small enough to finish or close with one focused PR.

Good examples:

```text
build: Build universal custodia-server with SQLite and PostgreSQL backends
install: Make make install production-safe
web-console: Polish responsive UI and logout and session UX
```

Bad examples:

```text
Finish Custodia
Improve everything
Make the UI nice
```

## Project fields

Use the native GitHub Project `Status` field for workflow state. Do not create a custom `Phase` field that duplicates `Status`.

| Field | Suggested values | Purpose |
| --- | --- | --- |
| Status | Inbox, Backlog, Ready, In progress, Review, Blocked, Done | Operational workflow state. |
| Area | core-server, store, signer-ca, admin-cli, client-cli, web-console, sdk, packaging, docs, ci, security, release | Code/product area. |
| Type | feature, bug, hardening, docs, refactor, test, packaging, release | Kind of work. |
| Program | phase-1, phase-2, phase-3, phase-4-lite, phase-5-sdk, phase-6-release, post-1.0 | Roadmap/program bucket. |
| Priority | P0, P1, P2, P3 | Scheduling priority. |
| Target | 0.1.0, 0.2.0, 1.0.0, post-1.0 | Intended release target. |
| Mode | lite, full, both | Deployment profile affected. |
| Risk | low, medium, high, security-critical | Review/security attention required. |

### Field meanings

- `Status` says where the work is now.
- `Program` says why the work exists in the roadmap.
- `Target` says when it should ship.
- `Area` says who should review it.
- `Risk` says how strict the review should be.

## Recommended views

### Triage

Filter:

```text
status:Inbox,Backlog
```

Group by:

```text
Priority
```

Use this view to decide what becomes `Ready`.

### Release 0.1.0

Filter:

```text
target:0.1.0
```

Group by:

```text
Status
```

Use this view before every release-readiness check.

### Install / Packaging / Lite

Filter:

```text
area:packaging
```

Group by:

```text
Status
```

Use this view for Lite install, universal build, packages and setup docs. Keep it scoped by `Area` rather than by `Mode`, because most install and packaging work affects both Lite and Full profiles.

### Security & Hardening

Filter:

```text
risk:high,security-critical
```

Group by:

```text
Risk
```

Use this view for production readiness, auth, crypto-boundary and operator-safety work.

### SDK / Clients

Filter:

```text
area:sdk,client-cli
```

Group by:

```text
Program
```

Use this view for client libraries, CLI behavior and cross-language compatibility.

### Web Console

Filter:

```text
area:web-console
```

Group by:

```text
Status
```

Use this view for responsive UI, session UX, metadata-only safety, audit visibility and operator workflows.

### Docs & Wiki

Filter:

```text
area:docs
```

Group by:

```text
Target
```

Use this view for README, Wiki, runbooks and shipped documentation alignment.

### Board

Use board layout with columns set to:

```text
Status
```

Keep this view unfiltered so it works as the canonical Kanban board.

### Roadmap

Use roadmap layout with filter:

```text
target:0.1.0,0.2.0,1.0.0
```

Group by:

```text
Target
```

Use this view for high-level planning only. Day-to-day execution should happen in the focused views above.

## Built-in automations

Keep automations minimal and predictable:

| Event | Action |
| --- | --- |
| New item added | Set `Status=Inbox`. |
| Auto-add to project | Add open issues and PRs matching `is:issue,pr is:open`. |
| Item closed | Set `Status=Done`. |
| Pull request linked to issue | Set `Status=In progress`. |
| Pull request merged | Set `Status=Done`. |
| Auto-archive items | Archive items matching `is:issue,pr is:closed updated:<@today-2w`. |
| Code changes requested | Set `Status=In progress`. |
| Code review approved | Set `Status=Review`. |
| Item reopened | Set `Status=Inbox`. |
| Auto-close issue | Keep disabled to avoid accidental issue closure from Project status changes. |

Do not over-automate priorities, targets or risk. Those fields require human judgment.

## Auto-add rule

Start with one broad auto-add rule for the repository:

```text
is:issue,pr is:open
```

Do not require a label for the first release queue. Labels can help routing later, but Project fields drive planning.

## Community issue templates

Issue templates should stay community-friendly. They should collect the problem, expected behavior, useful context, safety acknowledgements where needed and concrete checklists for maintainer-owned release tasks.

Do not require community users to understand Project internals such as `Program`, `Priority`, `Target`, `Mode` or `Risk`. Maintainers fill those fields in the Project after triage.

Keep security hardening templates explicit about disclosure safety and the opaque-secret boundary, but avoid asking for operational details that could expose sensitive deployments.

## Bootstrap issue set

Create these issues first and add them to `Custodia Roadmap`:

| Issue title | Area | Type | Program | Priority | Target | Mode | Risk |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `release: Close 0.1.0 release readiness` | release | release | phase-6-release | P0 | 0.1.0 | both | high |
| `build: Build universal custodia-server with SQLite and PostgreSQL backends` | packaging | packaging | phase-4-lite | P0 | 0.1.0 | both | high |
| `install: Make make install production-safe` | packaging | packaging | phase-4-lite | P0 | 0.1.0 | both | high |
| `packaging: Validate DEB/RPM server, client and SDK packages` | packaging | packaging | phase-6-release | P0 | 0.1.0 | both | high |
| `lite: Complete Lite install and backup and restore path` | packaging | feature | phase-4-lite | P0 | 0.1.0 | lite | high |
| `security: Review production readiness gates` | security | hardening | phase-6-release | P0 | 0.1.0 | both | security-critical |
| `web-console: Polish responsive UI and logout and session UX` | web-console | feature | phase-6-release | P1 | 0.1.0 | both | high |
| `sdk: Stabilize client SDK release policy` | sdk | docs | phase-5-sdk | P1 | 0.1.0 | both | medium |
| `docs: Audit README, Wiki and docs cross-links` | docs | docs | phase-6-release | P1 | 0.1.0 | both | medium |
| `ci: Ensure CI mirrors release-check and package smoke path` | ci | release | phase-6-release | P0 | 0.1.0 | both | high |

## How to work an item

1. Create or triage an issue.
2. Add it to `Custodia Roadmap`.
3. Fill Project fields.
4. Move `Status` to `Ready` only when the scope is clear.
5. Move to `In progress` only when work starts.
6. Link the PR.
7. Move to `Review` when the PR is ready.
8. Move to `Done` only after merge and docs/tests are aligned.

## Done criteria

An item is `Done` only when all applicable checks are true:

- code merged;
- tests updated or explicitly not needed;
- docs/Wiki updated when behavior changed;
- security boundary preserved;
- release/package impact documented;
- follow-up issues created for intentional residual debt.

## Relationship between Project, Wiki and repository docs

| Place | Stores |
| --- | --- |
| GitHub Project | Active work queue, status, priority, release targeting. |
| Wiki | Project history, phase closure, roadmap narrative, operator context. |
| Repository `docs/` | Versioned product documentation shipped with code. |

Do not duplicate long-form documentation inside Project item descriptions. Link to Wiki or repo docs instead.
