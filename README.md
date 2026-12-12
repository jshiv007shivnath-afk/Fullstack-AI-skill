# Fullstack AI Skills & Engineering Guardrails

A curated collection of production-grade **AI Coding Agent Skills (`SKILL.md`)**, deterministic **fail-closed hooks**, and **reference playbooks** designed for full-stack software engineering with **Claude Code**, **Claude.ai**, **Antigravity**, **Cursor**, and **OpenAI Codex** please read all the files for you safety.

Instead of relying purely on advisory prompts that AI agents can overlook during long sessions, each skill pairs structured engineering workflows with deterministic guardrails, verification scripts, and real-world compliance standards.

---

## Repository Structure

### Ready-to-Use Skills

| Skill File | Agent Skill Name | Coverage & Key Guardrails |
| :--- | :--- | :--- |
| [`Accessibility & UI Compliance Skill`](./Accessibility%20%26%20UI%20Compliance%20Skill) | `ui-accessibility-compliance` | WCAG 2.2 AA/AAA, WAI-ARIA 1.2/1.3 APG, APCA contrast, global legal compliance (EU EAA / EN 301 549, US ADA Title II/III, Section 508, India IS 17802 / GIGW 3.0 / SEBI), anti-dark-pattern rules (DSA, GDPR, CCPA/GPC, ROSCA, India CCPA), ESLint `jsx-a11y`, Biome, Stylelint, Storybook, `@axe-core/playwright`, and fail-closed PreToolUse/Stop hooks. |
| [`Automated Testing & E2E Coverage Skill`](./Automated%20Testing%20%26%20E2E%20Coverage%20Skill) | `automated-testing-e2e-coverage` | Risk-weighted testing across Unit, Integration (Testcontainers / real routers), API Contracts (`oasdiff`), Mutation checks (`StrykerJS` / `mutmut`), and Playwright E2E (`getByRole`, `storageState`, `page.clock`, `console`/`pageerror`/`5xx` gate). Includes `test-guard.py`, `run-test-gate.sh`, and read-only `test-quality-auditor` subagent. |
| [`Backend and Security Skill`](./Backend%20and%20Security%20Skill) | `backend-security-architecture` | OWASP API Top 10, NIST SP 800-63B-4, Argon2id, RFC 9700 OAuth 2.0/PKCE & CSRF, Razorpay & Stripe raw-body webhooks, immutable double-entry ledgers, PostgreSQL RLS + PgBouncer, zero-downtime Expand-Contract migrations, India DPDP Rules 2025 & RBI CoFT, plus a multi-phase audit stack (`cloudflare/security-audit-skill`, Gitleaks, Semgrep, Trivy, OWASP ZAP) and `backend-security-guard.py`. |
| [`CI/CD & Infrastructure Guardrail Skill`](./CI/CD%20%26%20Infrastructure%20Guardrail%20Skill) | `cd-infra-guardrail` | Risk-tiered CI/CD, Terraform/OpenTofu, Kubernetes, Helm, Argo CD/Flux, and Cloud IAM guardrails. Includes tokenized `shell_guard.py` PreToolUse hook, `preflight_iac.py`, `audit_cd_pipeline.sh`, OPA `blast_radius.rego`, Kyverno `image-verify.yaml`, and SLO burn-rate rollback rules. |
| [`Legacy Refactoring & Strangler Fig Skill`](./Legacy%20Refactoring%20%26%20Strangler%20Fig%20Skill) | `legacy-refactoring-strangler-fig` | Safe legacy modernization via Michael Feathers' characterization tests, Sprout/Wrap/Interface seams, Branch by Abstraction, Strangler Fig routing, Scientist shadow-read parity diffing, and Debezium CDC / Outbox DB decoupling. Includes `refactor-guard.py`, `verify-characterization-gate.sh`, and `parity-and-seam-auditor` subagent. |
| [`Performance & Optimization Skill`](./Performance%20%26%20Optimization%20Skill) | `performance-optimization` | Profile-first tuning for Core Web Vitals (**LCP**, **INP**, **CLS**), JS bundle splitting, PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)`, composite/partial/covering `CONCURRENTLY` indexes, N+1 elimination, keyset pagination, tenant-safe Redis caching, and CPU/heap profiling. Includes `perf-guard.py`, `verify-perf-gate.sh`, and `performance-verifier` subagent. |
| [`Zero-Breakage Skil`](./Zero-Breakage%20Skil) | `adding-features-safely` | 7-gate zero-regression feature integration protocol: blast-radius mapping, additive-only API/DB/UI design, characterization tests, live browser & adjacent-route sweeps, read-only `regression-auditor` subagent, `guard-destructive.sh` / `verify-before-stop.sh` hooks, and `.worktreeinclude` setup. |

---

## Architecture Principles

Every skill in this toolkit follows a **three-layer defense-in-depth** architecture:

1. **Progressive-Disclosure `SKILL.md`**: Keeps core workflow rules compact (`<500` lines / under compaction limits) while separating deep domain checklists into `references/` and executable validators into `scripts/`.
2. **Deterministic Fail-Closed Hooks (`.claude/settings.json`)**: Uses `PreToolUse` and `Stop` hooks (with exit code `2` and `"onFailure": "block"`) to prevent destructive DB/Git commands, `.env` secret leaks, lint/test bypasses (`--no-verify`, `.skip`), and premature completion claims.
3. **Independent Verification**: Enforces CLI ground truth (typechecks, builds, scanners, Playwright browser checks) and read-only subagent diff auditing before declaring any task done.

---

## Quick Usage

Each skill file contains the architecture overview, copy-paste-ready `SKILL.md`, optional `references/` / `scripts/` / `assets/`, `.claude/settings.json` hook configuration, and setup/validation commands.

1. Open the skill file relevant to your task (e.g., [`Backend and Security Skill`](./Backend%20and%20Security%20Skill)).
2. Copy the `SKILL.md` section into your project or personal skills directory:
   - **Project scope**: `.claude/skills/<skill-name>/SKILL.md`
   - **Personal scope**: `~/.claude/skills/<skill-name>/SKILL.md`
3. *(Optional, recommended)* Copy the companion `hooks`, `scripts`, `references`, and `.claude/settings.json` blocks from the file to enforce fail-closed guardrails automatically.
4. Validate your skill setup with:
   ```bash
   claude plugin validate .claude/skills
   ```
