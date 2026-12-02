# CLAUDE.md — obsidian-ai-pkb

Public guide (MIT) describing how to run an Obsidian vault as an AI-connected knowledge base. Documentation only: no code, no build, no tests.

Obsidian: `[[20_Development/Repo Structure]]` · Repo: `~/repos/projects/obsidian-ai-pkb`

## Files

| File | Purpose |
|---|---|
| `README.md` | The guide itself |
| `CLAUDE.md.example` | Fill-in template for a vault-root CLAUDE.md |
| `dashboard.md.example` | Dataview dashboard template |
| `frontmatter-reference.md` | Frontmatter schemas per note type |
| `process.md.example` | Process-note template (trigger → scope → rules → guardrails → output → run log) |
| `agent.md.example` | Topic-agent definition (Claude Code subagent): scoped tools, read-only default, fixed report |

## Rules

- **This repo is public.** Everything here is generic: `example.com` hostnames, RFC 1918 example subnets, no real names, domains, IPs, site names, people, or vault note paths that reveal personal details. Check every diff for leaks before committing.
- The guide describes patterns from Greg's real setup, but the source of truth for that setup is his vault and home CLAUDE.md, not this repo. Don't copy specifics across; generalize them.
- Keep the README's Table of Contents and "What Changed Since March" section in sync with any section added or renamed.
- Commit convention: `docs: <description>` or `fix: <what was fixed>`.
