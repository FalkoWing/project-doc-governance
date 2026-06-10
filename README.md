# project-doc-governance

An [Agent Skill](https://code.claude.com/docs/en/skills) that teaches coding agents (Claude Code, Codex, Cursor, …) how to create, organize, deduplicate, and maintain project documentation — AGENTS.md rules, document maps, architecture and requirement docs, plans, decisions, and archives.

## The problem it solves

In agent-assisted projects, documentation rots in a specific way: the same rule gets copied into AGENTS.md, CLAUDE.md, a spec, and a plan — then one copy gets updated and the others silently mislead every future agent session. Progress claims ("backend done") drift from code reality. Archived plans keep getting read as current guidance.

This skill makes an agent govern documentation around one idea: **every rule has exactly one authoritative home; everything else links to it.** It covers directory lifecycle (active vs. archive), a central document map, rule levels and conflict resolution, change-trigger update lists, a drift audit checklist, and writing rules.

The actual instructions live in [SKILL.md](SKILL.md) — that file is the single source of truth; this README only tells you what it is and how to install it.

## Installation

A skill is just a directory containing `SKILL.md`. Put this directory where your agent tool discovers skills:

**Claude Code**

```bash
# personal (all projects)
git clone https://github.com/<you>/project-doc-governance ~/.claude/skills/project-doc-governance

# or per project
git clone https://github.com/<you>/project-doc-governance .claude/skills/project-doc-governance
```

**Shared across multiple agent tools**

Keep one copy in a shared location (e.g. `~/.agents/skills/`) and symlink it into each tool's skill directory:

```bash
ln -s ~/.agents/skills/project-doc-governance ~/.claude/skills/project-doc-governance
```

## Usage

The skill triggers automatically when your request matches its description. Typical prompts:

- "Clean up the docs in this repo — there are duplicate and conflicting rules."
- "Set up AGENTS.md and a document map for this project."
- "Audit whether our docs still match the code before the next phase."
- "Archive the finished plans and update the reading order."

Or invoke it explicitly: `/project-doc-governance`.

## What's inside

```text
SKILL.md    the skill itself (instructions the agent loads)
README.md   this file (for humans browsing GitHub)
```

## License

MIT
