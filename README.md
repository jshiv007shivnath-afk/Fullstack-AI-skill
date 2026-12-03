# Fullstack-AI-skill
Production-grade guardrails and deterministic skills for AI coding agents (Claude Code, Cursor, codex and antigravity) to prevent code regressions, unsafe database operations, and API breakage.

# AI Agent Safety & Guardrails Toolkit for Claude Code

A production-grade, compaction-resilient suite of **skills**, **deterministic process hooks**, and **domain safety playbooks** engineered to prevent code regressions, unsafe database operations, and API breakage when using AI coding agents (Claude Code, Cursor, Aider).

---

## Overview

When working with AI coding assistants on complex codebases, non-deterministic model prompts can lead to hallucinations, skipped tests, or unintended side effects.

This toolkit enforces a **four-layer defense-in-depth architecture** that combines:
- **Model-guided workflows** (structured `SKILL.md` protocols & progressive context loading)
- **Deterministic OS-level hooks** (`PreToolUse` & `Stop` hooks executing outside the LLM context)
- **Domain safety playbooks** (Backend/DB, Frontend/UI, Legacy/Monorepo)
- **Stateless independent verifiers** (Read-only audit subagents)

---

##  Key Features & Capabilities

- **Zero-Regression Protocol (`adding-features-safely`):** Enforces a strict 7-gate verification workflow before any code feature is declared complete.
- **Deterministic PreToolUse Hooks:** Automatically blocks destructive shell commands (`prisma migrate reset`, `git push --force`, `rm -rf`, `DROP TABLE`) and test-tampering (`.skip`, `xit`, `@unittest.skip`).
- **Stop Verification Quality Gate:** Prevents the AI agent from finishing the turn if typecheck, linter, test suites, or production builds fail.
- **Expand-and-Contract Database Migrations:** Enforces lock-safe DDL and zero-downtime database patterns for PostgreSQL and MySQL.
- **Frontend & UI Safety:** Prevents global CSS leakage, route shadowing, and unversioned `localStorage` runtime crashes.
- **Independent Auditor Subagent (`regression-auditor`):** Runs a stateless, read-only inspection of `git diff` to eliminate self-grading bias.

---

##  Repository Structure

```text
.
├── .claude/
│   ├── agents/
│   │   └── regression-auditor.md        # Read-only audit subagent definition
│   ├── settings.json                   # Project-level hook bindings & deny rules
│   └── skills/
│       └── adding-features-safely/
│           ├── SKILL.md                 # Core 7-Gate Feature Protocol
│           ├── references/
│           │   ├── backend-api-db-safety.md
│           │   ├── frontend-ui-state-safety.md
│           │   └── legacy-and-monorepo-safety.md
│           └── scripts/
│               ├── guard-destructive.sh  # PreToolUse script guard
│               └── verify-before-stop.sh # Stop verification hook
├── .worktreeinclude                     # Automatic sync for .env files in Git worktrees
└── README.md                            # Documentation
⚙️ Installation & Setup1. Clone or Copy to Project Root

Copy the .claude/ directory into your project root:
# Clone the repository
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)

# Copy configuration to your project
cp -r YOUR_REPO_NAME/.claude /path/to/your/project/
2. Make Hook Scripts Executable

On macOS and Linux, grant execute permissions to the hook scripts:
chmod +x .claude/skills/adding-features-safely/scripts/*.sh
3. Install Dependencies

Ensure jq is installed on your system PATH (required by the Bash guard scripts):
# macOS
brew install jq

# Debian/Ubuntu
sudo apt-get install jq
The 7 Verification Gates Protocol

Whenever the AI agent is instructed to add a feature or refactor code, it executes through these sequential gates:
Gate 0: Preflight & Baseline Check: Confirms clean workspace state and verifies baseline test/build pass rates.
Gate 1: Blast-Radius Map & Scope Contract: Maps direct/transitive callers and publishes an explicit list of files allowed to be modified.
Gate 2: Additive & Backward-Compatible Design: Ensures zero breaking changes to existing APIs, DB schemas, or component props.
Gate 3: Characterization & TDD Tests: Pinpoints current untested legacy behavior before modifying production code.
Gate 4: Scoped Surgical Implementation: Applies changes in small, incremental batches with local checks after each edit.
Gate 5: Fresh CLI & Real-Browser Sweep: Runs full typecheck, test suites, production build, and adjacent route checks after the final edit.
Gate 6: Independent Audit & Zero-Regression Report: Executes the read-only regression-auditor agent to inspect diffs and provide a final rollback plan.
Deterministic Guardrails (.claude/settings.json)

The toolkit configures strict permission boundaries directly at the CLI/OS process boundary:
Denied Commands: Direct modification of .env files, git push --force, git reset --hard, and destructive database pushes.
Hook Timeouts: Configured with strict timeouts and onFailure: "block" behavior to guarantee fail-closed security.
Testing The Hooks

You can manually verify that the deterministic shell guards are functioning as expected:
# Test 1: Verify destructive command block
echo '{"tool_name":"Bash","tool_input":{"command":"npx prisma migrate reset --force"}}' \
  | .claude/skills/adding-features-safely/scripts/guard-destructive.sh

# Test 2: Verify test-tampering block (.skip)
echo '{"tool_name":"Edit","tool_input":{"file_path":"src/auth.test.ts","new_string":"it.skip(\"token check\", () => {})"}}' \
  | .claude/skills/adding-features-safely/scripts/guard-destructive.sh
 License

Distributed under the [link removed]. Feel free to use, modify, and distribute across your projects.

---

### Your Next Steps:
1. Create a file named `README.md` in your local project folder.
2. Copy and paste the Markdown content provided above.
3. In the repository URL, replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

Let me know if you run into any issues while uploading to GitHub or managing your files!
