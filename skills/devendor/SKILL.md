---
name: devendor
description: >-
  Audit and migrate an existing repository from any single-vendor or
  single-harness setup (Claude Code, Antigravity/Gemini CLI, OpenAI Codex, or
  Cursor) to a model-agnostic (Gemini, Claude, GPT) and harness-agnostic setup
  centered on AGENTS.md and .agents/. Handles root instructions, pure and
  orchestration skills, custom subagents, two-layer hooks, selective .gitignore
  rules, packaging, and companion docs. Use whenever the user invokes /devendor
  or asks to make a repo model-agnostic, agent-agnostic, or harness-agnostic,
  unify CLAUDE.md / GEMINI.md / AGENTS.md, or port a project between Claude
  Code, Antigravity, and Codex. For bootstrapping a brand-new undocumented repo
  from scratch, use init-project instead.
---

# Devendor: Make a Repository Model- and Harness-Agnostic

Refactor a repository's instructions, skills, subagents, hooks, `.gitignore`,
packaging, and docs so it works symmetrically across **models** (Gemini, Claude,
GPT) and **harnesses** (Antigravity/AGY, Claude Code, OpenAI Codex, Gemini CLI)
from a single source of truth — regardless of which harness the repo started in.

**Never modify files before presenting a concrete migration plan and getting
user confirmation.** Never read or touch paths containing `secret`, `token`, or
`key` (case-insensitive).

---

## Cross-Harness Compatibility Matrix

| Dimension | Antigravity (AGY) & Gemini CLI | Claude Code | OpenAI Codex |
| :--- | :--- | :--- | :--- |
| **Root instructions** | AGY auto-loads `AGENTS.md` and `GEMINI.md` (`@[label](path)` includes); standalone `gemini` CLI reads `GEMINI.md` and expands `@AGENTS.md` | Reads `CLAUDE.md` (expands `@AGENTS.md`) | Auto-loads `AGENTS.md` hierarchically (`AGENTS.override.md` overrides in a subtree) |
| **Instruction size cap** | **24,000 bytes** per file (truncates past cap) | High context cap (still benefits from concise root docs) | **32,768 bytes** (`project_doc_max_bytes` across chain) |
| **Local untracked overrides** | `.agents/rules/*.local.md` | `CLAUDE.local.md` | `AGENTS.override.md` |
| **Workspace pure skills** | `.agents/skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` (thin wrapper; no git symlinks on Windows) | `.agents/skills/<name>/SKILL.md` (also `.codex/skills/`) |
| **Custom subagents** | `.gemini/plugins/<pkg>/agents/<role>.md` (`subagent: true`, `mainAgent: false`, `tools: [...]`), mounted via `.agents/plugins.json` | `.claude/agents/<role>.md` (`tools: Read, Write, ...`; omit `model:` to inherit) | `.codex/agents/<role>.toml` (`name`, `description`, `developer_instructions`) |
| **Project hooks** | `.agents/hooks.json` (`cwd` = `.agents/`; stdout `{decision, reason}`) | `.claude/settings.json` (`cwd` = repo root; stdout `{hookSpecificOutput}`) | `.codex/hooks.json` (trust-hashed via `/hooks`) |

---

## Workflow

### Step 1: Audit Current Lock-In (Read-Only)

Inspect the repository (and global agent directories **only** if the user
explicitly authorizes out-of-repo access) across six areas:

1. **Instruction files & size limits:**
   - Find `AGENTS.md`, `AGENTS.override.md`, `CLAUDE.md`, `GEMINI.md`,
     `.agents/rules/`, `.cursor/rules/`, `.github/copilot-instructions.md`.
   - Record byte sizes (flag anything near or above 24,000 bytes).
   - Separate shared project facts from genuinely harness-specific mechanics
     (tool names, sandbox/worktree paths, shell syntax).
   - Flag hardcoded personal paths (`C:\Users\<user>\...`, `/Users/<user>/...`)
     and single-shell commands (e.g., bash-only `\` continuations or
     `VAR=val cmd` vs. PowerShell `$env:VAR = "val"; cmd`).
2. **Model lock-in:**
   - Find hardcoded model pins (`model: sonnet`, `opus`, `gpt-*`, `gemini-*`,
     `o3`, etc.) in subagent definitions, `.codex/agents/*.toml`,
     `.codex/config.toml`, or skill prompts.
   - Spot vendor-only helper skills referenced as hard dependencies rather than
     optional enhancements.
3. **Skills & subagents (any source harness):**
   - Inspect `.claude/skills/`, `.claude/agents/`, `.agents/skills/`,
     `.gemini/plugins/`, `.codex/skills/`, and `.codex/agents/`.
   - Classify each into:
     - **Pure skill:** Prompt/script workflow with no harness-specific subagent
       or tool API coupling.
     - **Orchestration skill / custom subagent:** Spawns subagents, messages
       workers, or declares harness-specific tool grants.
4. **Hooks & permissions (global vs. project):**
   - Inspect `.claude/settings.json`, `.agents/hooks.json`, `.codex/hooks.json`,
     and any repo hook scripts.
   - Flag project-specific hook logic leaking into global config, or single-harness
     hooks that need multi-harness stdin/stdout support.
5. **`.gitignore`, packaging, and companion docs:**
   - Check whether `.agents/`, `.claude/`, `.gemini/`, `.codex/` are
     blanket-ignored, haphazardly tracked, or leaking machine-local state
     (`settings.local.json`, worktrees, vendored stores).
   - Check packaging manifests (`pyproject.toml`, `MANIFEST.in`, `package.json`)
     and docs (`GIT_WORKFLOW.md`, `CONTRIBUTING.md`, `CHANGELOG.md`) for
     vendor-specific wording or accidentally packaged agent directories.
6. **Worktrees & branches:**
   - List active git worktrees and branches (`git worktree list`). Never prune a
     worktree solely because its branch is merged; flag stale ones for user review.

---

### Step 2: Present the Migration Plan & Align

Present a concise table of proposed changes and confirm open choices before
writing any files:

1. **Target branch/worktree:** Work on a dedicated branch/worktree (e.g.
   `.worktrees/devendor`) off the integration branch, not directly on `main`.
2. **Target harnesses & shims:** Confirm whether to include thin `CLAUDE.md` and
   `GEMINI.md` (`@AGENTS.md`) shims (Antigravity and Codex read `AGENTS.md`
   natively; standalone Gemini CLI needs `GEMINI.md` and Claude Code needs
   `CLAUDE.md`). Confirm whether Codex `.codex/agents/*.toml` / `.codex/hooks.json`
   adapters are needed now or deferred.
3. **Pure vs. orchestration skill split:** Confirm which skills stay pure under
   `.agents/skills/<name>/SKILL.md` vs. which need the `SPEC.md` + adapter split.
4. **Content & worktree cleanup:** Confirm personal-path scrubs, bulky reference
   extractions, and any stale worktrees or tracked vendor files to remove.

---

### Step 3: Execute Atomically in a Worktree

Record the baseline test count and runtime first, then commit in small, atomic
units following these five rules:

#### Rule 1: Canonical `AGENTS.md` (< 24 KB) + Thin Shims
- **Preserve git history:** Use `git mv` when promoting an existing `CLAUDE.md`,
  `GEMINI.md`, or Codex `AGENTS.override.md` to `AGENTS.md`. If multiple root
  files already exist, merge shared facts into `AGENTS.md` and deduplicate.
- **Stay under 24,000 bytes** (aim for 14–20 KB) so neither AGY (24 KB cap) nor
  Codex (32 KiB cap) truncates it. Move bulky reference material (schemas, API
  catalogs, cloud runbooks) into `.agents/references/<topic>.md` and link to it
  from `AGENTS.md` for on-demand reading.
- **Neutralize content:**
  - Replace vendor headers ("This file provides guidance to Claude Code...")
    with `# AGENTS.md`.
  - Move genuinely harness-specific mechanics (e.g. `.claude/worktrees/<name>`,
    AGY PowerShell vs. Claude/Codex Bash quirks, Codex sandbox flags) into the
    corresponding shim file.
  - Scrub personal paths (`C:\Users\<user>`, `/Users/<user>`) in favor of
    repo-relative placeholders (`<main-checkout-root>/.venv`) or `$HOME`.
  - Provide both PowerShell and POSIX shell forms when env-var syntax or line
    continuations differ (e.g. setting `$env:PYTHONPATH = "<worktree>"` vs.
    `PYTHONPATH=<worktree>` when sharing a single `.venv` editable install across
    worktrees).
  - Never put `@local.md` imports in tracked files (gitignored imports break
    worktrees and fresh clones); rely on harness-native local overrides instead.
- **Write thin shims:**
  - `CLAUDE.md`:
    ```markdown
    @AGENTS.md
    ```
    Add a short `## Claude Code notes` section *only* if needed (e.g.,
    `.claude/worktrees/<name>`, or reminding Claude to edit `.agents/skills/`
    rather than `.claude/skills/` wrappers).
  - `GEMINI.md` (when included):
    ```markdown
    @AGENTS.md
    ```
    Use bare `@AGENTS.md` — **not** Antigravity's `@[AGENTS.md](AGENTS.md)`
    include syntax — so standalone Gemini CLI expands it while Antigravity
    (which loads `AGENTS.md` natively) does not double-load it.
  - **Codex:** Needs no root shim (`AGENTS.md` is native).

#### Rule 2: Eliminate Model Lock-In
- Remove hardcoded `model:` fields from subagent manifests (or set `"inherit"`
  where a schema requires a value) so subagents inherit the active Gemini,
  Claude, or GPT model unless the user explicitly pins a tier.
- Mark optional vendor/ecosystem skills as *"activate if available in your
  harness"*.

#### Rule 3: Symmetric Skills & Subagents (Windows-Safe, No Shadowing)
- **Pure skills** (no harness-specific subagent/tool API calls):
  1. `git mv` the canonical skill to `.agents/skills/<name>/SKILL.md` (auto-loaded
     by AGY and Codex).
  2. Require valid YAML frontmatter with `name` (matching `<name>`) and a
     non-empty `description` (required by AGY and Codex; optional in Claude Code).
  3. Make command snippets cross-shell safe (avoid bash-only `\` line
     continuations where PowerShell is also used).
  4. For Claude Code, create a **thin wrapper** at `.claude/skills/<name>/SKILL.md`
     instead of a git symlink (git symlinks break on Windows clones without
     Developer Mode + `core.symlinks=true`, and Claude Code does not auto-inline
     `@path` inside `SKILL.md`):
     ```markdown
     ---
     name: <name>
     description: <same description as .agents/skills/<name>/SKILL.md>
     ---

     # <Skill Title>

     Read and follow the canonical skill definition in
     [.agents/skills/<name>/SKILL.md](../../../.agents/skills/<name>/SKILL.md)
     at the repository root.
     ```
- **Orchestration skills & custom subagents** (incompatible tool/subagent schemas):
  - **Avoid the shadowing trap:** AGY and Codex auto-scan `.agents/skills/*/SKILL.md`,
    and higher-priority matches shadow same-named adapter skills instead of merging
    them.
  - **Canonical spec:** Store shared, harness-free workflow logic in
    `.agents/skills/<name>/SPEC.md` (goal, inputs, steps, thresholds, output
    schemas) and shared role prompts in `.agents/skills/<name>/agents/<role>.md`.
  - **Thin harness adapters** (each instructs the agent to read `SPEC.md` /
    `agents/<role>.md` first and binds only native mechanics):
    - **Claude Code:** `.claude/skills/<name>/SKILL.md` + `.claude/agents/<role>.md`
      (Claude `tools:` list, no `model:`).
    - **AGY / Gemini:** `.gemini/plugins/<pkg>/` (`plugin.json` +
      `skills/<name>/SKILL.md` + `agents/<role>.md` with `subagent: true`,
      `mainAgent: false`, `tools: [...]`), mounted via `.agents/plugins.json`
      (`{"entries": [{"path": ".gemini/plugins"}]}`). Account for async wakeup
      semantics when orchestrating sequential subagents.
    - **Codex:** `.codex/agents/<role>.toml` (`name`, `description`,
      `developer_instructions` pointing to `.agents/skills/<name>/agents/<role>.md`
      and `AGENTS.md`).

#### Rule 4: Two-Layer Hook Architecture (`deny` Precedence & Tamper Guards)
- **Precedence constraint:** Across AGY, Claude Code, and Codex, all matching
  `PreToolUse` hooks run and **`deny` always wins** (`deny > force_ask/ask > allow`).
  A project hook cannot override a global `deny`.
- **Clean partition:** Keep global hooks generic (blocking raw restricted CLIs,
  SDKs, or credential paths while allowing hyphenated project wrapper shims).
  Put project-specific wrapper gates in `.agents/hooks/<gate>.ps1` (or `.sh`) as
  a single multi-harness script that inspects the incoming JSON payload shape
  (`toolCall` for AGY, `tool_input` for Claude Code, or Codex's hook payload)
  and emits the matching response schema.
- **Register via relative paths** in `.agents/hooks.json`, `.claude/settings.json`,
  and/or `.codex/hooks.json`.
- **Self-protection & worktree pins:** Match file-write tools as well as shell
  commands so project hooks `deny` agent edits to `.agents/hooks*`, `hooks.json`,
  `settings.json`, and hash-pin files. Resolve gitignored pin files across
  worktrees with `git rev-parse --git-common-dir`.
- **Session cache hazard:** Harnesses cache hook paths at session start. Never
  delete an active global hook script mid-session, and commit/register new
  in-repo hook config JSONs *last* so setup edits do not self-block mid-flight.

#### Rule 5: `.gitignore`, Packaging, and Companion Docs
- **`.gitignore`:**
  - Always ignore worktrees and local overrides:
    ```gitignore
    .worktrees/
    .claude/worktrees/
    .claude/settings.local.json
    *.local.md
    AGENTS.override.md
    ```
    *(Never use `*local*`, which silently ignores valid source/test files like
    `local_utils.py` or `localization.py`.)*
  - When tracking curated hooks, plugins, or adapters inside `.agents/`,
    `.claude/`, `.gemini/`, or `.codex/`, use default-deny (`<dir>/*`) plus
    explicit `!` allowlists for tracked files (un-ignoring every parent directory
    along nested paths, e.g., `!.agents/skills/`, `.agents/skills/*`,
    `!.agents/skills/<name>/`).
- **Packaging:** Check `pyproject.toml`, `MANIFEST.in`, and `package.json` so
  sdists/wheels/tarballs do not accidentally ship `AGENTS.md`, `CLAUDE.md`,
  `GEMINI.md`, `.agents/`, `.claude/`, `.gemini/`, or `.codex/`.
- **Companion docs:** Update `GIT_WORKFLOW.md`, `CONTRIBUTING.md`, or
  `CHANGELOG.md` to reference `AGENTS.md` and use agent-neutral phrasing.

---

### Step 4: Verify & Hand Back

1. **Size check:** Confirm `AGENTS.md` is under `24,000` bytes.
2. **Manifest validation:** Parse every modified `.json` and `.toml` file
   (adapters, plugins, hooks) and confirm zero syntax errors.
3. **Lock-in scan:** Grep `git ls-files` for personal usernames/home paths,
   hardcoded `model:` pins, and residual vendor names (`claude`, `gemini`,
   `codex`, `copilot`), verifying only intentional shim/adapter/ignore entries
   remain.
4. **Ignore check:** Run `git check-ignore` on `.worktrees/foo`, `CLAUDE.local.md`,
   and `AGENTS.override.md` (must match) and on `src/local_utils.py` (must NOT
   match).
5. **Hook tests:** Pipe synthetic stdin payloads (matching each target harness
   schema) into every project hook script and verify `deny`, `ask`/`force_ask`,
   `allow`, and tamper-guard paths.
6. **Project checks:** Run the repo's linter and test suite; report before/after
   test counts and runtime, plus any post-session user actions (reloading hooks,
   re-pinning wrapper hashes, or approving `.codex/hooks.json` via `/hooks`).
