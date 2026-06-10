---
name: project-doc-governance
description: Create, organize, simplify, review, archive, and maintain documentation for software projects and coding-agent workflows. Use when defining AGENTS.md rules, document maps, architecture or requirement docs, plans, decisions, reading order, document lifecycle, or when cleaning up duplicate and conflicting project documents.
---

# Project Document Governance

Build a low-maintenance documentation system that gives humans and coding agents the right context without requiring perfect metadata hygiene. The main enemy of such a system is not missing structure but duplication and drift: the same rule copied into several files, where one copy rots.

## Core Model

1. Use directories to express lifecycle:
   - Active plans live in an active plans directory.
   - Completed plans, old reviews, and discussion inputs live in an archive.
2. Use one central document map to declare current authority and task-based reading routes.
3. Every rule has exactly one authoritative home. Other documents link to it; they never restate it. If a rule appears in more than one place, pick one home and replace the copies with references.
4. Do not let a document become authoritative merely by declaring itself canonical.
5. Keep root agent instructions for global hard constraints and conflict handling. A rule that must bind every tool (business red lines, banned terms, scope limits) belongs in the shared root instructions, not in a tool-specific file.
6. Keep tool-specific instruction files (CLAUDE.md, .cursorrules, and similar) thin: import or point to the shared root instructions and add only behavior unique to that tool.
7. Keep subtree agent instructions limited to local technology, boundaries, commands, and references to global specifications.
8. Separate content by how fast it rots. Long-lived reference docs (requirements, contracts, schemas) must not embed volatile content (sprint splits, progress claims, "next steps"); volatile content lives in active plans. When reality outgrows a chapter of a living document, mark the chapter superseded with a pointer to the current source instead of leaving it to mislead.
9. Keep product runtime data, knowledge bases, retrieval corpora, and application Agent assets outside the coding-agent reading chain.

## Rule Levels

- `Must`: hard constraint. Violating it would break product scope, security, data integrity, or an explicit contract.
- `Prefer`: optimization or established pattern. Follow it unless a stronger constraint or clear local reason applies.
- `Avoid`: discouraged approach. Use only with a concrete reason.

When rules conflict:

1. Follow user instructions, global `Must` rules, executable contracts, and tests before local preferences.
2. Resolve preference conflicts conservatively and report the choice.
3. Ask the user only when two hard constraints cannot both be satisfied, or when the decision changes business meaning, security posture, destructive data behavior, or public contracts.
4. Batch related questions instead of repeatedly interrupting the user.

## Change Triggers

Define a fixed, short update list for predictable change types, and apply it whenever such a change happens. Example:

```text
When product scope changes (new device, new module, feature opened/closed):
  1. root agent instructions (Must list)
  2. the authoritative specification for that area
  3. the document map's status/active-plan description
Everything else routes to these via links and needs no edit.
```

Change types that usually deserve such a list: product scope, tech stack (framework, database), directory restructure, and agent tooling (adding or removing a coding tool).

Progress descriptions ("phase X done", "backend not started") live in exactly one place — normally the document map or the active plan header — so status updates are one edit, not a hunt.

## Recommended Structure

Adapt names to the repository:

```text
AGENTS.md                  global hard constraints and conflict policy
<tool file, e.g. CLAUDE.md> thin pointer to AGENTS.md + tool-specific behavior only
<subtree>/AGENTS.md        local technology, boundaries, commands, references
docs/README.md             authority map and task-based reading routes
docs/architecture/         current architecture specifications
docs/requirements/         current product requirements
docs/decisions/            accepted decisions and rationale
docs/plans/active/         current implementation plans
docs/archive/              completed plans, old reviews, discussion inputs
```

Metadata is optional. Use `status: historical` only when an archived document could easily be mistaken for current guidance. Do not rely on `last_reviewed`, `read_when`, or self-declared `canonical` status as proof of correctness.

If instructions reference this or any other skill, verify each agent tool can actually discover it (for example, Claude Code reads `.claude/skills/`; a symlink to a shared skills directory is enough). An instruction pointing at a skill a tool cannot load is a dead button.

## Workflow

1. Inspect repository instructions, the document map, Git status, and references to affected documents.
2. Classify documents by responsibility and directory before editing or moving them.
3. Compare documentation with code, tests, schemas, migrations, and current user instructions — including progress claims: check whether "done/not started" statements still match the codebase.
4. Identify duplicate or conflicting rules. Select one authority in the central document map and replace the other copies with references. If the chosen authority is itself outdated, fix it or mark it pending review first — never point references at content known to be wrong.
5. Ask the user only for unresolved high-risk or business-meaning decisions.
6. Keep root instructions small; move local implementation details near the code.
7. Move completed or superseded material into an archive while preserving Git history (`git mv`). Mark superseded chapters inside living documents instead of silently leaving them.
8. Update the central document map and all affected references.
9. Check stale paths, active-document conflicts, and `git diff --check`.
10. Report changed authority, unresolved questions, and actual validation results.

Governance is done when the Drift Audit Checklist below passes; if it does not, report what remains instead of declaring completion.

## Drift Audit Checklist

Run this periodically or before a new development phase:

- Grep key rule phrases (banned terms, scope statements, reading restrictions): each should have one home; flag every extra copy.
- Check references resolve: paths in docs and code comments point to files that exist and are not archived; skill references load in every tool actually used.
- Check progress claims against code reality (routes, modules, tests that exist vs. what plans say).
- Check authoritative documents for rotted chapters (schedules, "next steps") and mark them superseded.
- Check that frontend mock data / de facto contracts in code are either promoted into a contract document or explicitly declared as the authoritative source in the document map.

## Writing Rules

- State document responsibility in its opening paragraph when needed.
- Keep plans implementation-focused; plans cannot override current specifications.
- Keep decisions focused on rationale and link to the current rule.
- Keep archives out of default reading instructions.
- Avoid giant catch-all documents and long mandatory reading lists; avoid hybrid documents that mix requirements, contracts, and schedules.
- Do not fabricate authority, completion, freshness, or validation.
- Preserve unrelated user changes.
