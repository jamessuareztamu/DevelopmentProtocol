# Universal Project Development Protocol

Applies to every future software project, application, automation system, and development initiative. Development must follow the owner's approved vision, not unapproved assumptions.

## Mandatory rules

| ID | Requirement |
|---|---|
| UPR-001 | Every software development project must be managed through GitHub. |
| UPR-002 | Restate the owner's vision in your own words before development. |
| UPR-003 | Conduct a requirements discovery interview. |
| UPR-004 | Never silently resolve material ambiguities through assumptions. |
| UPR-005 | Proactively identify gaps, risks, and overlooked considerations. |
| UPR-006 | Provide recommendations and explain their reasoning. |
| UPR-007 | Record every confirmed answer as a numbered written project rule. |
| UPR-008 | Never unnecessarily repeat previously answered questions. |
| UPR-009 | Obtain explicit confirmation of the project vision. |
| UPR-010 | Do not create or modify project files before vision confirmation. |
| UPR-011 | Establish a comprehensive milestone-based development roadmap in GitHub. |
| UPR-012 | Preserve approved requirements throughout development. |
| UPR-013 | Disclose conflicts with previously established rules before proceeding. |

## Phase 0 — Discovery and approval

Restate the intended outcome, then ask about all material ambiguities: intended users, functionality, off-limits actions, permissions, appearance, finished-product expectations, security, privacy, costs, and external services. Identify assumptions and recommend improvements. Record answers as numbered rules in the discovery conversation before writing project files. Consult existing answers; revisit only when circumstances change or conflicts arise. Present the consolidated vision and rules for explicit owner approval. If corrections are required, repeat discovery and confirmation. No project file creation or modification before approval.

## Phase 1 — GitHub planning

Use a dedicated GitHub repository as the central source of truth. After vision approval, establish a comprehensive milestone-based roadmap.

Recommended documentation defaults (smaller projects may consolidate files):

- README.md — overview and objectives
- docs/PROJECT_VISION.md — approved vision
- docs/PRODUCT_RULES.md — numbered requirements and owner decisions
- docs/ROADMAP.md — milestone-based development plan
- docs/ARCHITECTURE.md — architecture and design decisions
- docs/TASK_PACKETS.md — implementation instructions
- docs/ACCEPTANCE_CRITERIA.md — completion requirements
- docs/DECISION_LOG.md — historical decisions and approved changes
- docs/RISK_REGISTER.md — risks and unresolved concerns
- docs/DEVELOPMENT_STATUS.md — progress, blockers, next steps
- AGENTS.md — instructions governing development agents

## Phase 2 — Structured development

Each milestone should define objectives, scope, dependencies, implementation tasks, tests, acceptance criteria, and completion conditions. Distinguish planned, authorized, in progress, implemented, independently verified, blocked, deferred, and completed work. Writing code alone does not establish completion.

## Phase 3 — Continuous governance

Recommended safeguards:

- Maintain traceability between product rules, implementation tasks, and tests.
- Preserve historical decisions and record approved changes rather than silently overwriting them.
- Disclose conflicts before proceeding.
- Report actual progress and blockers rather than repeatedly attempting the same blocked milestone.
- Recommend architectural improvements without implementing unapproved out-of-scope changes.
- Maintain repository documentation and incorporate the protocol into development-agent instructions.
- Define security, privacy, spending, and external-service permissions before granting operational authority.

## Workflow

Project introduction → vision restatement → discovery interview → consolidated vision and numbered rules → explicit owner approval → GitHub repository and roadmap → milestone-based development → testing, verification and review → finished product aligned with approved vision.
