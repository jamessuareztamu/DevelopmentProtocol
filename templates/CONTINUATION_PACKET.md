# Continuation Packet — Template

Use at significant handoff boundaries under the [Context and Memory Management Protocol](../CONTEXT_MEMORY_PROTOCOL.md). Replace placeholders only with verified information or mark `UNKNOWN / UNVERIFIED` or `NOT APPLICABLE` with a reason. Do not include credentials, restricted data, or private conversation content in public repositories. A packet cannot confer authorization.

## 1. Identity and checkpoint

- Project / repository (owner/name and repository ID):
- Packet date/time and author:
- Applicable protocol revision:
- Branch and exact authorized baseline commit:
- Current commit / working-tree status (including uncommitted changes, if verified):
- PR numbers, exact heads and merge status:
- Checkpoint location and active tests/processes (or none if verified):

## 2. Governing requirements

- Approved vision and product-rule references / revisions:
- Current milestone, stage, task-packet and acceptance-criteria references:
- In-scope work and exclusions:
- Dependencies, applicable architecture decisions, and project-specific governance:

## 3. Owner authorization and limits

| Decision / grant | Source and date | Scope and status | Restrictions, expiry or revocation |
|---|---|---|---|
| | | | |

- Budget / approved spending:
- External-service, data and environment permissions:
- Forbidden actions, exceptions and merge/approval boundaries:
- Unverified or missing permissions (do not assume):

## 4. Development status

| Milestone / task | Status | Evidence / exact revision | Remaining acceptance conditions |
|---|---|---|---|
| | | | |

Use explicit states: planned, authorized, in progress, implemented, independently verified, blocked, deferred, cancelled, completed. Do not conflate implementation with acceptance.

## 5. Tests and independent reviews

| Test / review | Environment and revision | Actual result / verdict | Evidence reference and limitations |
|---|---|---|---|
| | | | |

- Outstanding verification:
- Known gaps or unavailable evidence:

## 6. Historical context and unresolved issues

| Decision, blocker or failed attempt | Source / date | Verified, unverified or superseded | Impact and recovery conditions |
|---|---|---|---|
| | | | |

- Deferred, cancelled, revoked and superseded work:
- Contradictions, assumptions and open owner questions:
- Additional source references (authorized storage only):

## 7. Next authorized action

- Precisely scoped next step:
- Preconditions and required verification:
- Stop conditions, escalation and decisions needed:
- Work that must not begin:
- Running work coordination / safe resumption:

## 8. Handoff verification

- [ ] Repository identity, exact revisions and working-tree facts verified or limitations disclosed.
- [ ] Current rules, approvals, restrictions, budgets and exclusions preserved.
- [ ] Completion, test and review claims supported by referenced evidence.
- [ ] Blockers, failed approaches, deferred/cancelled work and stopping conditions preserved.
- [ ] Historical sources distinguished from authoritative decisions; conflicts marked.
- [ ] No credentials, secrets or unauthorized sensitive information included.
- [ ] Next action is authorized; missing authorization or evidence is disclosed.
- [ ] Receiving session must reconcile current sources before resuming affected work.

## 9. Context transition record

- Reason for handoff or compaction:
- Method used (native compaction, fresh session, agent handoff, or other supported method):
- Second Brain retrieval status and relevant authorized source references:
- Information omitted, unavailable, stale or not verified:
- Confirmation that active implementation/testing was not interrupted solely for compaction:
- Receiving session reconciliation status (complete separately after re-reading current sources):
