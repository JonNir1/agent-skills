# agent-skills

[![skills.sh](https://skills.sh/b/JonNir1/agent-skills)](https://skills.sh/JonNir1/agent-skills)

Model- and harness-agnostic Agent Skills for Claude Code, Antigravity, and OpenAI Codex, built to keep repositories and workflows portable across AI coding tools.

## Skills

| Skill | Description | skills.sh |
| :--- | :--- | :--- |
| [`devendor`](skills/devendor/SKILL.md) | Audit and migrate a repository from a single-vendor or single-harness setup (Claude Code, Antigravity/Gemini CLI, Codex, or Cursor) to a shared `AGENTS.md` + `.agents/` architecture. | [JonNir1/agent-skills/devendor](https://skills.sh/JonNir1/agent-skills/devendor) |

## Installation

Install all skills in this repository:

```bash
npx skills add JonNir1/agent-skills
```

Or install a single skill:

```bash
npx skills add JonNir1/agent-skills --skill devendor
```
