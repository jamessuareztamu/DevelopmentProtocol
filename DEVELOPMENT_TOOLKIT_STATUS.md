# Universal Development Toolkit — Qualification Status

## Owner-accepted security reconciliation (AISEC-R3-EXEC-02)

Current dispositions supplement the historical qualification snapshot below. This review used `f874edcca41568d0b2e0519a8f4d1483b9589038` and the [AI Skill Security Protocol](AI_SKILL_SECURITY_PROTOCOL.md).

| Reviewed component | Current disposition and evidence |
|---|---|
| [Anthropic Frontend Design](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design) `c82f95bc9d46711013adb11f692bcd915f559ce0` | **QUALIFIED — OWNER ACCEPTED.** Only `frontend-design` was installed. Its two reviewed files had complete static coverage, no bundled executable scripts or runtime dependencies, and one reviewed contextual false positive. Codex discovery and a synthetic design exercise succeeded. Project use remains subject to applicable approvals. |
| Impeccable 4.13.16 | **QUALIFIED — REFERENCE-ONLY, OWNER ACCEPTED.** Two Codex and three Claude user hook handlers were removed. Both configurations parsed and private backup integrity was verified. Executable detector use and automatic hooks remain unauthorized. Verification covered the identified user-level files. |
| NVIDIA SkillSpector 2.14.0 | **QUALIFIED — EX-001 scope.** Official pinned distribution for static scanning with `--no-llm` on every scan. EX-001 permits online OSV dependency name/version checks. External LLM analysis is prohibited. Report incomplete coverage and use appropriate complementary review. |
| Local ParlayAPI MCP, Superpowers 7.1.0 brainstorming, Caveman 4.0.1 caveman-compress | **SUSPENDED.** Local ParlayAPI session attribution and process disposition remain open. The separate hosted connector remains on hold with permissions and billing unknown. |
| UI UX Pro Max v2.15.0 and full Vercel Agent Skills comparative candidate at `18e8440f8e9eebe072fe1617bf19af957e942a97` | **BLOCKED** in the reviewed package scopes. Future versions and separately reviewed subsets require their own evidence and approval. |

Affected optional Caveman modules and the Sites starter remain withheld from adoption. Dependency remediation and project-specific use require their own authorization. Raw evidence remains in the owner's private audit archive.

**Status:** Reported qualification complete with exceptions; adoption may proceed within the approved scope. This is a sanitized status snapshot dated 2026-12-18, not a machine inventory, a security certification, a new development rule, or authorization for new installations.

## Governing baseline

- [Universal Project Development Protocol](README.md) — UPR-001–013 remain authoritative.
- [Development Toolkit catalog](DEVELOPMENT_TOOLKIT.md) — candidate selection, compatibility, costs, and safeguards.
- Baseline revision read via GitHub: `8e99558f33b5ed676afb8bcba7948236fc502130` (merged DevelopmentProtocol PR #1).
- Verified baseline Git blob IDs: README.md `a2bf79693dcca27f219dbb79253c1c13ddf612fc`; DEVELOPMENT_TOOLKIT.md `95e91f8cf4decba1730f4d1bed06ac65f26183f0`. The 13 numbered mandatory rules are present.

The owner authorized user-level toolkit setup, configuration and disposable qualification, with zero additional spending, no modification of existing project repositories, no interruption of active sessions and no exposure of credentials or private project data. This status document supplements, but does not change, the two governing files.

## Evidence boundaries

Two owner-supplied summaries of a native Windows Codex installation and follow-up qualification session are the source of installation versions, smoke-test outcomes, and reported independent review findings below. The final summary reported **10 qualified components, 1 partially verified, 1 deferred, and 1 blocked** (13 components, counting Ruff and uv individually). The underlying local qualification report, raw logs, installer manifests, test artifacts, and independent reviewer record were not provided to the documentation author for direct inspection.

**Independently verified for this documentation change:** GitHub baseline revision, file presence and blob IDs, and UPR-001–013. No native Windows installation, security finding, dependency resolution, test run, spending record, or local configuration was independently reproduced by the documentation author. “Reported independent review” refers to the separate reviewer described in the supplied qualification summary, not a new review conducted for this status file. Versions reflect reported installation-time pins; they are not assertions of current upstream latest versions.

The aggregate final qualification result is preserved as reported; the summary did not explicitly identify the partially verified component or enumerate all ten qualified components. Individual rows therefore distinguish observed-in-report smoke-test evidence from a formal per-tool verdict rather than inventing missing classifications.

## Component status

| Component | Reported version / pin | Reported evidence and disposition |
|---|---|---|
| Superpowers | 7.1.0 | Installed from pinned upstream marketplace tag; loaded in a fresh Codex session. Use for planning, implementation and review within owner-approved rules. |
| GitHub Spec Kit | 1.5.1 | Installed as isolated user-level CLI; disposable Codex/PowerShell initialization succeeded. Selective project use only; no automatic scaffolding of existing repositories. |
| Context7 | 4.9.14 | Local MCP configured without an API key or OAuth; MCP initialization and public FastAPI documentation retrieval succeeded. Public documentation only, free access; no private indexing or credentials. |
| Serena | 2.1.0 attempted | **DEFERRED — not installed or configured.** Initial install stalled; follow-up isolated Python 3.13.3 environment was created, but wheel-only dependency resolution stopped at `proxy-tools==0.1.0`. Original stall's cause remains unproven. See exceptions below. |
| Playwright CLI + Skills | 0.1.27 | CLI and global Codex skill installed; synthetic loopback button interaction returned expected result. Missing favicon 404 noted as incidental. Scope to approved local/staging UI with isolated browser profile. |
| Impeccable | 4.13.16 | Existing installation retained; manual testing passed. One redundant discovery entry disabled; its files retained. Fresh skill catalog showed one active entry. Existing global hooks were explicitly outside qualification; manual invocation only until separately reviewed. |
| Vercel Agent Skills | vercel-react-best-practices 1.0.0; commit `18e8440f8e9eebe072fe1617bf19af957e942a97` | Selected skill installed; no separate behavioral test result included in the supplied summaries. Use only for relevant React/Next.js work. |
| Semgrep Skills | code-security; commit `68177b8830f96cd9d10dacbb14dde2566360503d` | **BLOCKED — installed, disabled, not qualified.** Review reported genuine scope and filesystem guidance concerns. Do not enable or rely on the skill pending separate review and approval. |
| Hypothesis | 6.177.1 | Installed in disposable Python 3.11 environment only; one generated property test passed. No project dependency modification or global installation implied. Adopt per approved Python project. |
| Ruff | 0.17.6 | Installed in alternate isolated user-level uv tools directory; synthetic `check` and `format --check` passed. Use scoped checks without unapproved blanket fixes. |
| uv | 0.13.4 | Existing install retained; original and alternate tool directories reportedly accessible under normal Windows account. Managed sandbox access error persists; alternate directory lists Ruff and Spec Kit. No upgrade, permission change or lock deletion. |
| Gitleaks | 8.30.1 | Official Windows x64 archive checksum reportedly matched; synthetic custom-rule scan found and redacted expected match. Scope scans to approved repositories, redact outputs and retain findings privately. |
| OSV-Scanner | 2.8.0 | WinGet installer hash reportedly verified; offline public PyPI database scan detected 13 expected findings in an intentionally outdated synthetic dependency fixture, returning expected nonzero finding status. Use approved offline manifests and dated vulnerability database. |

## Exceptions and disposition

### Semgrep code-security — blocked

The initial installation reported a Socket critical warning (two gptSecurity alerts) and a Runlayer warning affecting four files. The follow-up reported independent review traced both Socket alerts to illustrative examples explicitly marked unsafe; this explains those triggers but does not clear the entire skill. The Runlayer report identified four flagged files; one warning mapped to an unsafe example, while three lacked reproducible trigger details. The reviewer also reported substantive concerns about scope and filesystem guidance. Markdown-only content can influence an agent's actions even when no executable scripts are bundled.

The skill remains disabled. Use scoped local defensive code review and the public [OWASP ASVS](https://asvs.owasp.org/downloads/) as a reference. The alternative does not imply a separate scanner or paid service. Reconsider the disabled skill only with a reviewed pinned revision, clear scope/data boundaries, evidence resolving pertinent warnings and owner-approved activation. Do not infer malicious intent or complete safety from these reported findings.

### Serena — deferred

The follow-up achieved an isolated Python environment but could not complete the selected wheel-only dependency resolution. Neither the original silent stall's cause nor a general Windows incompatibility has been established. No executable or MCP configuration is claimed. Native Codex navigation remains the fallback. Do not repeat installation without a relevant development need and new evidence supporting a safe solution.

### uv — limited sandbox access

Windows access-denied error 5 was reported only inside the managed sandbox; both tool directories worked under the normal Windows account. This supports a sandbox-context limitation, not a confirmed corrupt lock or broken Windows ACL. Preserve the functioning alternate user-level directory. Do not change ACLs, delete lock files, bypass sandbox restrictions, or upgrade uv to resolve an unproven cause.

### Impeccable — manual scope

Manual functionality reportedly passed and duplicate skill discovery was resolved. Pre-existing automatic global hooks were excluded from qualification because they may write project state. Do not treat the manual test as approval of these hooks; keep automatic invocation out of the adopted scope unless separately inspected and approved. Any existing hook behavior must be reconciled before using it in a protected project.

## Adoption decision and follow-up

The reported toolkit is sufficiently functional for relevant, authorized project work without waiting for Serena or the blocked Semgrep skill. Use only the functionality covered by evidence and current project permissions. Existing project baselines remain unchanged; adopting selected tools for an existing project requires the applicable owner-authorized scope, not an automatic migration. New projects consult README.md and DEVELOPMENT_TOOLKIT.md first and use this document as a separate reported-status reference.

- Keep the exact pinned versions and scoped use documented privately in the native installation inventory; verify discovery in the actual development environment when needed.
- Do not reinstall working tools or repeat completed checks without a material reason. A project-specific smoke test remains necessary when functionality or permissions differ from the disposable test.
- Do not treat installation, a successful synthetic test, or this catalog as security certification or blanket operational permission.
- Keep Semgrep disabled, Serena deferred, uv alternate storage intact and Impeccable automatic hooks outside the qualified scope.
- Reassess only when evidence, requirements, tool versions or authorization materially change. Optional exceptions must not block unrelated authorized development.
- Reported additional expenditure: **$0**. Existing project repositories reportedly remained outside the write scope and UPR-001–013 were preserved.

No device identifiers, local report paths, credentials, private source, logs, or private machine inventory are included here. The complete local report and diagnostic evidence should remain in approved private storage. A later status update should add evidence and date-specific changes without silently rewriting historical qualification claims.

This file is a documentation snapshot, not a request to install, activate, upgrade, or configure any tool, modify an existing project, open external data access, or spend money.
