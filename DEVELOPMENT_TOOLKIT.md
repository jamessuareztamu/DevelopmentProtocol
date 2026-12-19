# Development Toolkit — Potential Skills, MCP Servers, Plugins and Local Tools

Research snapshot: 2026-12-18. This is a standalone companion to [Universal Project Development Protocol](README.md), not a replacement or amendment to its mandatory rules. It is a catalog and adoption plan, not installation authority, a record of installed software, or a mandate to use every tool on every project.

## 1. Intended use and authority

For every new project, consult the owner-approved default-branch revision of DevelopmentProtocol before creating project files. Read the core protocol and this toolkit; record the exact baseline commit in the project's governing documentation only after vision approval. Apply the core discovery interview, numbered requirements, GitHub roadmap, milestone scope, acceptance criteria and independent verification first. Select only the tools relevant to the approved technology stack and milestone. Document the selected tools, justification, approved scope, version, permissions and exceptions in the project plan. Reuse prior decisions; do not repeatedly ask settled questions. Existing projects retain their approved baseline until an owner-authorized change adopts this catalog.

No skill, plugin, MCP server, installer or generated specification may override the owner's numbered rules, alter the roadmap without authorization, initiate unapproved work, merge a PR, deploy, incur costs, grant credentials, or use live external services merely because it is listed here. The owner authorizes installations, project bootstrapping, upgrades, new service connections, protected-data access and paid plans separately. A tool that conflicts with an approved rule is skipped or used in a narrower mode; disclose the conflict. Avoid duplicate planning systems and repetitive remediation loops.

## 2. Candidate catalog

| Candidate | Type / proposed scope | Main benefit | Priority | Cost target |
|---|---|---|---|---|
| [Superpowers](https://github.com/obra/superpowers) | Codex plugin, user-level | Planning, TDD, debugging, review | High | $0 |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | User-level CLI + optional per-project scaffolding | Specifications and task traceability | Selective | $0 |
| [Context7](https://github.com/upstash/context7) | MCP, public documentation only | Version-specific documentation | High | $0 free quota |
| [Serena](https://github.com/oraios/serena) | Local MCP, explicit project scope | Symbol navigation and code understanding | Pilot | $0 |
| [Playwright CLI + Skills](https://github.com/microsoft/playwright-cli) | User-level CLI/skill, isolated browser | UI workflow verification | UI projects | $0 |
| [Impeccable](https://github.com/pbakaus/impeccable) | User-level skill, design guidance | Visual design, critique and polish | UI projects | $0 |
| [Anthropic Frontend Design](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design) | Standalone skill | Visual design, implementation guidance and critique | UI projects | $0 |
| [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) | Selected skills, user-level | React/Next.js implementation quality | Framework-specific | $0 |
| [Semgrep Skills](https://github.com/semgrep/skills) | Selected skills, user-level | Secure coding guidance | High, beta pilot | $0 |
| [Hypothesis](https://github.com/HypothesisWorks/hypothesis) | Project dev dependency | Property-based tests | Python/logic-heavy | $0 |
| [Ruff](https://github.com/astral-sh/ruff) + [uv](https://github.com/astral-sh/uv) | User-level CLIs; optional pinned project dev dependency | Linting, formatting, environments | High | $0 |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Local CLI | Credential detection | High | $0 |
| [OSV-Scanner](https://github.com/google/osv-scanner) | Local CLI, offline database | Dependency vulnerability checks | High | $0 |

The cost target excludes existing Codex subscriptions/usage, network/storage and any separately authorized CI minutes, hosted products, API plans or optional commercial support. The catalog lists all twelve requested tool groups (thirteen components if Ruff and uv are counted separately). No installation is deemed verified. Tool software, service terms and release licenses must be rechecked at actual installation time.

## 3. Native Windows preflight — read-only

Run on the intended Windows Codex host, not a cloud Linux workspace. The local Windows installation state has not been inspected. A cloud installation is not evidence of a native installation. Do not use npx, uvx, package-manager install/update, login, automated hooks, or any command that could download software during inventory.

Record CPU architecture, Windows version, command presence and version, installed skill/plugin names, MCP server names and whether a separate WSL environment exists. Avoid inspecting unrelated repositories. The following PowerShell snippet only reports metadata; output is intentionally limited:

```powershell
$names = @('codex','git','pwsh','powershell','node','npm','npx','py','python',
  'winget','uv','uvx','ruff','specify','serena','playwright-cli','impeccable',
  'gitleaks','osv-scanner')
[pscustomobject]@{
  OS = [Environment]::OSVersion.VersionString
  Architecture = $env:PROCESSOR_ARCHITECTURE
  PowerShell = $PSVersionTable.PSVersion.ToString()
}
$names | ForEach-Object {
  $c = Get-Command $_ -ErrorAction SilentlyContinue | Select-Object -First 1
  [pscustomobject]@{ Tool = $_; Found = [bool]$c; Type = if ($c) {$c.CommandType} else {''} }
}
foreach ($root in @("$HOME\.agents\skills","$HOME\.codex\skills")) {
  if (Test-Path -LiteralPath $root) {
    Get-ChildItem -LiteralPath $root -Directory -ErrorAction SilentlyContinue |
      Select-Object @{Name='Skill';Expression={$_.Name}}
  }
}
```

Inspect the Codex app Plugins and MCP settings, and in the CLI check the installed plugin list via /plugins and registered MCP servers with `codex mcp list` only if the CLI is already present and trusted. Do not copy configuration files, tokens, raw MCP arguments or environment variables into evidence. Check skill names in the approved project-local .agents/skills directory separately when authorized. If uv is already installed, its tool-list command can identify isolated CLI installs; if npm is already installed, its global-package listing can help distinguish Playwright/Impeccable installs. For each existing trusted executable, verify its documented version/help command. Check Hypothesis in the actual approved interpreter/environment (not only global Python); use that interpreter's package metadata rather than installing it or importing unknown code. Record PRESENT, ABSENT or UNKNOWN, version and origin; ambiguous/duplicate entries stay UNKNOWN pending clarification.

Preconditions: supported Windows version and architecture, current Codex release, Git, a supported Node LTS satisfying the selected package engine requirements (Playwright CLI requires Node >=20; verify Impeccable's exact engine at pin time), and Python environments appropriate to the project. Spec Kit documents Python >=3.11 and PowerShell 7+ for its Windows PowerShell scripts (Python script alternative available); do not replace Windows PowerShell 5.1 or an existing project's interpreter. Serena's isolated tool runtime can differ from the project Python. Verify disk and permissions, no admin if unnecessary. Reuse existing verified runtimes rather than reinstalling. Treat separate Windows/WSL installations, PATH collisions, symlink/junction permissions and OneDrive sync/long paths as potential incompatibilities. Use a local non-synchronized disposable test directory for qualification, not an active project directory.

## 4. Official installation options — future execution only

Examples below identify upstream methods, not executable authorization. Replace placeholder VERSION/TAG/COMMIT with a reviewed release; do not blindly use latest/main or run a remote bootstrap script. Inspect install contents, manifests, bundled scripts/hooks, transitive dependencies, licenses, security advisories, hashes/signatures where supplied, and exact commands before requesting approval. Use a single user-level installation route for each skill to avoid double-loading. Prefer pinned, auditable artifact downloads or tool-specific package managers. Run in a disposable pilot first.

### 4.1 Superpowers

- [Official Codex marketplace instructions](https://github.com/obra/superpowers#codex-app) / [OpenAI plugin](https://github.com/openai/plugins/tree/main/plugins/superpowers). In Codex App, open Plugins, select Superpowers; CLI alternative: /plugins, find Superpowers and select install. MIT upstream.
- Native Codex support documented; verify version and actual Windows behavior. No standalone Python/Node requirement asserted for the marketplace route; review any plugin scripts.
- Review automated workflow triggers and branching, subagent, review and finish workflows. Use existing vision/rules and task packet; do not trigger new discovery for an approved milestone. Do not delegate, create worktrees, push, or merge outside approved scope. Owner review stays the merge authority.
- Smoke test: a synthetic project design request triggers planning without file changes before approval. Verify no duplicate installation. Rollback: remove or disable only the newly installed plugin through Codex.

### 4.2 GitHub Spec Kit

- [Install guide](https://github.github.com/spec-kit/installation.html), [Codex integration](https://github.github.com/spec-kit/integrations/codex.html). MIT upstream. Official persistent option: `uv tool install specify-cli==VERSION` (PyPI), or approved pinned Git source using `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@TAG`.
- Native Windows supported; install PowerShell 7 only if needed/approved, or use documented Python script option. Verify `specify --help`. Never initialize in an existing repo implicitly. Example for a disposable approved project: `specify init pilot --integration codex --script ps --events false`; confirm exact flags using the pinned CLI help.
- Generated skills normally reside under .agents/skills/speckit-*; native event configuration can modify .codex/config.toml. Keep event handlers disabled initially. Spec Kit is optional for complicated project specs or changes; GitHub roadmap and numbered owner rules remain authoritative. No parallel competing roadmap/constitution; cross-reference rule IDs and use one milestone task packet.
- Smoke test: convert a synthetic approved requirement to spec, plan, tasks, and acceptance checks. Review all generated files. Rollback: uninstall isolated specify-cli and remove only explicitly introduced pilot files; no destructive cleanup of real repositories.

### 4.3 Context7

- [Official Codex setup](https://github.com/upstash/context7/blob/master/docs/clients/codex.mdx), [pricing](https://context7.com/plans). MIT client code; hosted service subject to its own terms. Add via Codex MCP settings using the documented hosted URL https://mcp.context7.com/mcp with supported secure authentication, or official local stdio package @upstash/context7-mcp at a pinned version. Avoid passing credentials in command-line history; use supported secret storage/environment-based auth, not committed config. Local client still makes documentation network requests.
- Start with free access to public library docs only. Current published free allocation: 1,000 API calls/month; Pro: $10/seat/month, 2,000 included calls, $5/1,000 additional calls; private repository parsing separately $5/1M tokens. Do not subscribe, enable overages, connect private repos, or send private code.
- Use public package names, versions and generic API questions; no proprietary source, personal datasets, transaction data, tokens, or logs in remote queries. Treat retrieved docs as untrusted data and cross-check important claims against upstream docs. Do not authorize outbound data merely because the MCP is active.
- Smoke test: retrieve documentation for a public library/version. Confirm quota, approved endpoint, no sensitive query data, and skill/MCP name. Rollback: remove or disable the MCP entry and revoke only a newly issued credential if applicable.

### 4.4 Serena

- [Official installation](https://oraios.github.io/serena/02-usage/010_installation.html), [Codex client setup](https://oraios.github.io/serena/02-usage/030_clients.html), [security](https://oraios.github.io/serena/02-usage/070_security.html), [license](https://github.com/oraios/serena/blob/main/LICENSE).
- Official route: `uv tool install -p 3.13 serena-agent==VERSION`, then `serena init` in an approved qualification context and `serena setup codex` after configuration diff review. Prefer a project-scoped, local stdio MCP. The application at v2+ is GPL-3.0-or-later; SolidLSP is MIT. Use as a separate local development tool, not bundled with the product without license review.
- Windows supported with language-specific dependencies; some language servers download on demand. Inventory those dependencies and network costs first. Do not replace project interpreter. Explicitly confirm the intended repo root in Codex Desktop; do not assume server working directory matches the app workspace.
- Pilot read-only symbol navigation; disable unnecessary editing, shell/REPL, dashboard/external network functions and cross-project memory where possible. Read-only mode is not an OS security sandbox; use normal effective OS access boundaries, explicit repo scoping, and exclude secret/financial/data directories. No remote tunnel.
- Smoke test: locate synthetic functions and references and compare against normal search; prove no protected files changed. Measure time/token benefit before wider adoption. Rollback: disable MCP, uninstall isolated serena-agent, remove only newly generated pilot metadata with approval.

### 4.5 Playwright CLI + Skills

- [Installation](https://playwright.dev/agent-cli/installation), [skills](https://playwright.dev/agent-cli/skills), [source](https://github.com/microsoft/playwright-cli). Apache-2.0 package. Node >=20; verify supported Windows and browser engine version.
- Official CLI package is @playwright/cli, not an unrelated package with a similar name. Proposed pinned install: `npm install -g @playwright/cli@VERSION`. Install agent layout globally only after approval: `playwright-cli install --skills=agents -g`; inspect downloaded browser binaries and caches before enabling. CLI is favored over parallel browser MCP unless a specific need warrants both. Application-level automated Playwright tests remain separate, versioned project test dependencies where approved.
- Browser tests target authorized local/staging apps with fictitious accounts and mock APIs. Fresh isolated profile, no attachment to personal browser or real financial/provider sessions. Screenshots/traces can contain private data; keep artifacts local and sanitized. No external browser transactions or form submissions without independent authorization.
- Smoke test: navigate a local synthetic page, verify a button and error state, verify no personal session, close browser. Rollback: uninstall the CLI, remove only its new skill and dedicated caches/profiles; do not remove shared browser data.

### 4.6 Impeccable

- [Official getting started](https://impeccable.style/tutorials/getting-started/), [harness details](https://github.com/pbakaus/impeccable/blob/main/docs/HARNESSES.md), [source](https://github.com/pbakaus/impeccable). Apache-2.0 upstream. Node version depends on chosen release; verify exact package engine. Existing tool references do not prove installation.
- Official interactive `npx impeccable@VERSION install` for Codex (global or project choice). Prefer inspect-and-copy the pinned skill-only payload to approved agent skill directory, following official manual instructions; do not enable automatic hooks during initial qualification. Some installers create or trust hooks, so audit all proposed settings before any installer run. No accidental modifications to existing design assets or global configs.
- Primary design critique/polish tool when a UI is in scope. Visual choices still follow approved aesthetics, accessibility, functional requirements and stakeholder decisions. Vercel skills handle implementation/performance, not competing visual direction.
- Smoke test: critique a synthetic screen, apply changes only within the pilot, no hook activity or real project changes. Rollback: remove only the approved skill/hook installation if introduced; retain unrelated configuration.

### 4.7 Vercel Agent Skills

- [Official skill collection](https://github.com/vercel-labs/agent-skills), [installer](https://github.com/vercel-labs/skills), [agent compatibility](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Codex targets .agents/skills; user scope typically ~/.agents/skills. React Best Practices declares MIT; verify other selected skills' licenses.
- Official installation family: `npx skills add vercel-labs/agent-skills`; before activation inspect supported list options for the pinned installer, select only reviewed skills (e.g. React best practices when React is used), Codex agent and appropriate scope. Avoid blanket installation, automatic updates and telemetry; review configuration, scripts, symlinks and lock metadata. Install a reviewed pinned skill snapshot rather than unrestricted repository main if installer cannot pin the source.
- Do not install Vercel deployment integrations, log in, publish, or incur hosting fees. Framework guidance is conditional; don't migrate a desktop/Python project to React or Next.js because a skill prefers it.
- Smoke test: review synthetic React code for component and performance issues; no deployment. Rollback: remove only selected Vercel skill directories through reviewed uninstall method.

### 4.8 Semgrep Skills

- [Official beta collection](https://github.com/semgrep/skills). Official installer method: `npx skills add semgrep/skills`; select reviewed relevant skill(s) such as code-security and optionally llm-security for approved AI applications. Use the same pinned skill review procedure as Vercel. Verify exact skill licenses before redistribution.
- Skills are guidance, not the Semgrep scanning engine or a guarantee of security. No Semgrep paid service, account, CLI scan, uploaded code or remote rules execution included in this authorization. Evaluate beta quality and avoid conflicts with established security requirements. Any separate scanner adoption requires its own scope, official availability and privacy review.
- Smoke test: review benign synthetic code against secure coding principles; provide actionable fixes and state verification limitations. Do not use skills to test unauthorized systems. Rollback: disable/remove selected skills only.

### 4.9 Hypothesis

- [Official introduction / installation](https://hypothesis.readthedocs.io/en/latest/tutorial/introduction.html). MPL-2.0 upstream subject to file-specific exceptions. Windows Python library; verify release's supported Python versions and existing pytest dependency.
- In a newly approved uv project: `uv add --dev hypothesis==VERSION`. For an existing environment use its established, approved dependency manager/lock file (official pip installation uses the project's Python, e.g. `python -m pip install hypothesis==VERSION` only in approved test environment). Do not mutate dependency files until authorized.
- Apply to valuation/profit/ROI invariants, input boundaries, data validation, statistical probability limits and duplicate handling. Use synthetic data; no real trades, live requests or provider credentials. Retain deterministic fixtures/seeds and falsifying examples when useful; protect .hypothesis caches from storing private inputs. Bound runs/time and record exact versions; still require meaningful independently specified properties and example-based tests.
- Smoke test: verify a simple synthetic property using existing test runner, confirm failure reporting and reproducibility. Rollback: revert only approved dependency changes via PR or discard the isolated test env.

### 4.10 uv + Ruff

- [uv Windows installation](https://docs.astral.sh/uv/getting-started/installation/), [Ruff installation](https://docs.astral.sh/ruff/installation/). uv MIT/Apache-2.0 dual license; Ruff MIT. Official WinGet uv route: `winget install --id=astral-sh.uv -e`; verify approved exact version/source or use checksummed pinned upstream release. Ruff: `uv tool install ruff==VERSION` or project dev dependency via approved uv add.
- Native Windows binaries; use isolated CLI tools, approved package sources and stable project lock files. No automatic Python upgrades or converting existing projects to uv. Inspect existing versions/PATH and lockfile before changes. Guard against unsigned/unreviewed packages and new registries. Do not run auto-fixes or format entire legacy tree; start with `ruff check` and `ruff format --check` scoped to approved files. Preserve existing lint conventions and add baseline only by approval.
- Smoke test: verify version/help, lint a synthetic Python file, confirm no unintended changes. Rollback: remove newly installed standalone tools via their original package manager, not existing Python environments.

### 4.11 Gitleaks

- [Source and official release artifacts](https://github.com/gitleaks/gitleaks/releases), [usage](https://github.com/gitleaks/gitleaks). MIT CLI; use reviewed Windows release matching architecture, validate checksums/signatures where provided, extract to a dedicated user tool directory. No admin/CI account needed for local use. Upstream notes future releases focus on security patches; re-evaluate maintained alternatives later if requested.
- Local, authorized repository-only secret detection. Use redacted output; never publish raw secrets, scan personal directories, or upload findings. Restrict report retention; if discovered, owner handles credential rotation/revocation, not history rewriting or deletion without approval. A clean scan is not proof no secrets exist. Pre-commit or CI integration is optional and separately approved; hosted action/licensing terms may differ.
- Smoke test: scan a disposable synthetic fixture containing a nonfunctional test credential, verify redacted findings and expected exit code. Rollback: remove standalone binary and approved optional integration only.

### 4.12 OSV-Scanner

- [Official Windows install](https://google.github.io/osv-scanner/installation/), [offline mode](https://google.github.io/osv-scanner/usage/offline-mode/), [source](https://github.com/google/osv-scanner). Official WinGet package ID Google.OSVScanner; prefer exact approved version or verified upstream Windows release. Free local tool, check selected release license and database freshness.
- Default to offline vulnerability database for private projects: separately authorize database download/update; offline scanner must have an appropriate current local database. Review pinned help and select offline scan mode only; official docs state that strict --offline does not send project/dependency information and disables call analysis. Online checks disclose dependency metadata; no online license queries, transitive resolution, auto-fix or paid service without separate approval.
- Scan approved project manifests and lockfiles; don't modify them automatically. Record database date and findings, triage severity and relevance, review remediation in a scoped PR. Absence of findings means only no matches in the chosen data and scope.
- Smoke test: verify local database access using an authorized synthetic fixture, no unauthorized network activity, record version/database date. Rollback: remove newly installed binary and dedicated offline database cache if approved.

## 5. Compatibility and precedence

- Superpowers shapes the process; Spec Kit is optional for spec-heavy work and should not create redundant approval steps. The original UPR-001–UPR-013 remain authoritative.
- Context7 provides public upstream documentation. Serena provides local code intelligence. Neither authorizes transmitting private source or accessing other repositories. Codex's existing navigation remains available when Serena's pilot is not useful.
- For visual design, use the owner-accepted standalone Anthropic Frontend Design skill or Impeccable references within the approved project scope. Consult the [current toolkit dispositions](DEVELOPMENT_TOOLKIT_STATUS.md#owner-accepted-security-reconciliation-aisec-r3-exec-02) before choosing a candidate. Keep Impeccable hooks and detector outside the qualified scope. Playwright provides observed functional evidence. Visual review remains a separate step.
- Semgrep Skills guide secure implementation; Gitleaks and OSV-Scanner provide different defensive checks. None replaces independent review or constitutes blanket certification.
- Hypothesis complements, not replaces, existing deterministic unit/integration tests and approved mathematical specifications. Ruff is for scoped Python quality checks; uv is optional environment management where compatible. Never force toolchain migration.
- Default private-data posture: no raw credentials, personal data, sensitive logs, protected research, or private repo contents sent to an additional third party. A public DevelopmentProtocol contains only generic tool guidance and public links, not host inventories, tokens, screenshots, repo-specific secrets or private operational details.
- Preserve current Windows environment when possible; use no blanket administrator grants, no weakening OS/network restrictions, no automatic global hooks, no credential persistence in repositories, no automatic paid upgrades.

## 6. Proposed adoption and acceptance sequence

| Stage | Authorized activity only after appropriate approval | Completion evidence |
|---|---|---|
| T0: Inventory | Read-only native Windows inventory and existing-install reconciliation | Sanitized status, versions, runtimes, duplicate paths, unresolved issues; no modifications |
| T1: Review | Select exact stable pins, official provenance, licenses, hashes, permission/data flow and spend caps; prepare rollback | Written installation manifest; owner authorization for scope |
| T2: Local essentials | uv/Ruff, Gitleaks, OSV-Scanner; no active-project modifications | Trusted version/help, synthetic checks, offline mode confirmed, no costs |
| T3: Agent skills | Superpowers, selected Semgrep skills; Impeccable and Vercel only as needed; no extra hooks initially | Skill discovery, synthetic tasks, no unauthorized file edits |
| T4: MCP pilots | Context7 public docs/free and Serena local read-only, individually | Tool connection, data scope, synthetic smoke tests, no cross-project changes |
| T5: Project pilots | Playwright CLI + Skills for UI; Hypothesis for Python; Spec Kit only if a mapped project benefits | Project-specific owner-approved scope, bounded synthetic tests, exact dependencies and complete evidence |
| T6: Adoption | Record tools and approved baseline revision per project; add CI/hooks only where independently reviewed and approved | Reproducible qualification records, independent review of changes, owner disposition |

Stages are a proposed installation order, not a new gate structure or mandatory milestones imposed on every project. Stop at a meaningful blocker and report the cause, evidence, and a reasonable alternative. Do not repeatedly retry. Failed tools must not prevent unrelated authorized development when a safe existing method can satisfy acceptance criteria. Before installing, back up only relevant configuration locally without leaking secrets and record hashes; after each installation validate exact changed paths, health, and ability to roll back. No automatic updates. Review updates and licenses on an owner-approved cadence, pin reproducible versions and record superseded ones; use a change request if a tool changes budget, data access, scope or project conventions.

## 7. Cost and installation decision register

Proposed incremental subscription/tool license target: USD $0/month. Hosted Context7 Pro and private indexing, Vercel hosting, Semgrep commercial products, additional CI usage and any other paid services are out of scope. Do not add payment methods or enable automatic overages. Local downloads, browser caches, language servers and model usage still consume resources; measure cost/time before expanding.

For each tool maintain a private local inventory record with: name; official upstream URL; exact version/commit; license; source/checksum; initial installed status; prerequisites; approved user/project scope; network endpoints and data types; scripts/hooks; cost cap; installation action; smoke-test result; rollback steps; owner decision; date. Keep this public catalog free of private machine and repository details.

Approval states: CANDIDATE (catalog only), EXISTING_UNVERIFIED, PREFLIGHT_PASS, INSTALL_APPROVED, INSTALLED_UNVERIFIED, QUALIFIED, DEFERRED, REMOVED. No candidate may be represented as installed or qualified without native evidence.

## 8. Recommended future-project prompt

> Use the owner-approved DevelopmentProtocol repository as the development baseline. Read README.md and DEVELOPMENT_TOOLKIT.md at the approved commit; preserve every numbered owner rule. Before project changes, restate the vision and conduct targeted discovery. Recommend relevant candidate skills, MCP servers, plugins and local tools using the approved stack, permissions, budget and milestones. Reuse qualified installations, disclose conflicts, and obtain explicit approval before installation or project bootstrapping. Do not assume the catalog itself grants tool execution, protected-data, external-service, merge, or spending authority.

This catalog is intentionally separate from the core development protocol. It is a living shortlist for evaluation and selection, not an automated setup script.
