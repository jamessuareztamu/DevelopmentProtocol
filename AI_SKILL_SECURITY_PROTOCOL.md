# AI Skill Security Protocol

**Status:** Owner-approved protocol; implementation through project records is governed by UPR-028–UPR-042.

This protocol governs the security review, installation, update, and continued use of AI skills, plugins, MCP servers, and agent extensions across projects. It supplements UPR-001–UPR-027. Approval to install a scanner or to follow this protocol does not itself authorize installing another covered tool.

## Numbered rules

| ID | Requirement |
|---|---|
| UPR-028 | Apply this protocol to all AI skills, plugins, MCP servers, and agent extensions used in projects. |
| UPR-029 | Audit all existing installations against this protocol and record findings in the relevant project's security record. |
| UPR-030 | Obtain explicit owner approval before installing any covered tool. |
| UPR-031 | Require NVIDIA SkillSpector and applicable complementary security tools when assessing covered tools. Use static scanning by default. External AI analysis requires separate owner approval. |
| UPR-032 | Use an official NVIDIA-maintained SkillSpector distribution. SkillSpector still requires the normal owner installation approval under UPR-030, but no separate independent review before its installation. |
| UPR-033 | Rescan and obtain owner approval before applying every update to a covered tool. |
| UPR-034 | Suspend an existing tool with a suspected security issue while it awaits owner review. |
| UPR-035 | Record approved tool version numbers. Cryptographic hashes are not required. |
| UPR-036 | Keep additional spending at $0 unless the owner explicitly approves a cost. |
| UPR-037 | Prefer local analysis. Obtain separate owner approval before sending scan data to an external service. |
| UPR-038 | Maintain a separate security record in each project that uses covered tools. |
| UPR-039 | Block installation until scan coverage is sufficient and verified. Report incomplete or unsupported analysis as incomplete, not as a clean result. |
| UPR-040 | Require independent review before installation only for tools classified as elevated risk. |
| UPR-041 | Block installation while high or critical security findings remain unresolved. |
| UPR-042 | Review lower-severity findings before deciding whether to approve installation. |

## Interpretation and application

- UPR-032 waives only a separate independent review for SkillSpector itself; it does not waive owner installation approval, version recording, zero-cost limits, or applicable privacy controls.
- UPR-037 applies to any external transfer, including dependency lookups. Obtain owner approval before such transfers; use local/offline data sources where available and adequate for the required coverage.
- UPR-039 requires coverage to be adequate for the tool and its contents. State scan limits, unsupported files, failed analyzers, and unassessed plugin components. Do not describe an incomplete scan as a pass.
- UPR-034 is for an already installed tool with a suspected security issue. UPR-041 blocks new installation while high or critical findings remain unresolved.
- A passing scan is evidence for review, not a guarantee of safety. Assess permissions, dependencies, executable components, source, and any plugin components the scanner does not cover.
- Record the tool and version, source, project, scan date, scan mode, coverage and limitations, findings and dispositions, approvals, and review evidence in the relevant project's security record. Do not put credentials or private scan inputs in the record.
- Classify elevated risk based on access to credentials or sensitive data, ability to execute code or make network calls, broad system or repository permissions, autonomous actions, and other material impact. Record the rationale. Where elevated-risk status is unclear, treat it as elevated until reviewed.

## Installation decision gate

Approve installation only when owner approval is recorded, required scans have adequate verified coverage, no high or critical findings remain unresolved, lower-severity findings have been reviewed, external transfers and costs have been separately approved when applicable, and independent review is complete for elevated-risk tools.
