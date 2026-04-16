# Building a Personal Knowledge Base with Obsidian and AI

A practical framework for turning Obsidian into a persistent, AI-connected knowledge base — designed for sysadmins, homelabbers, and anyone managing complex infrastructure who's tired of re-explaining themselves to AI every session.

---

## Table of Contents

- [The Problem](#the-problem)
- [The Core Idea](#the-core-idea)
- [Why Obsidian](#why-obsidian)
- [The Framework](#the-framework)
  - [Vault Structure](#vault-structure)
  - [Frontmatter Standards](#frontmatter-standards)
  - [The CLAUDE.md File](#the-claudemd-file)
  - [Hub and Dashboard Pattern](#hub-and-dashboard-pattern)
  - [Backlinks as Connective Tissue](#backlinks-as-connective-tissue)
  - [Note Quality Tiers](#note-quality-tiers)
  - [Best Practices Document](#best-practices-document)
- [Connecting AI via MCP](#connecting-ai-via-mcp)
  - [What MCP Does](#what-mcp-does)
  - [The AI Workflow](#the-ai-workflow)
  - [Session Protocol](#session-protocol)
- [Real-World Examples](#real-world-examples)
- [Getting Started](#getting-started)
- [Tools and Plugins](#tools-and-plugins)
- [Design Principles](#design-principles)
- [What Not To Do](#what-not-to-do)
- [How the System Evolves](#how-the-system-evolves)

---

## The Problem

Every conversation with an AI assistant starts from zero. You explain your infrastructure, re-describe your network topology, clarify your naming conventions, and remind it about decisions you made last week.

The built-in memory features in ChatGPT and Claude help a little, but they store arbitrary snippets without structure. There's no hierarchy, no organization, and no way to know what the AI actually remembers. You end up with an AI that sometimes recalls your dog's name but forgets your entire DNS architecture.

If you manage a homelab, a business, or any complex system, this context tax is enormous. You're spending 20% of every session just getting the AI back up to speed.

## The Core Idea

**Stop relying on AI memory. Build your own.**

Turn Obsidian into an externalized memory that you control — structured, queryable, and directly accessible to AI. Your notes become the AI's context. Because you control the files, the context is always accurate, always current, and always structured the way you think.

Instead of feeding context to the AI, you put the AI inside your knowledge base.

## Why Obsidian

- **Plain Markdown files** — no vendor lock-in, no proprietary format, works in any editor
- **Local-first** — your data lives on your machine, syncs however you want (iCloud, Syncthing, Git)
- **`[[Wikilinks]]`** — create a navigable knowledge graph between notes
- **Dataview plugin** — query your notes like a database using frontmatter metadata
- **Plugin ecosystem** — templating, linting, tag management, kanban boards
- **AI-compatible** — plain text files that any AI tool can read directly

The closest alternative is Notion, but as a proprietary database it's significantly harder to inject as structured context into AI tools.

---

## The Framework

### Vault Structure

Organize by domain, with numbered top-level folders. The numbering keeps things in a predictable order when browsing.

```
00_Resources/       — Templates, references, vault meta docs
01_Network/         — Networking, DNS, VPN, security
02_Servers/         — Servers by site, services by app
03_Devices/         — Personal devices, electronics
04_Automation/      — Home automation, scripts, scheduled jobs
05_Projects/        — Active and completed projects
  └── Development/  — Code projects, tools
06_Logs/            — Lab journal, troubleshooting logs
07_Apps/            — Software, licenses, configurations
10_Personal/        — Health, recreation, cooking, family
20_Development/     — Code, repos, dev environment
88_Incoming/        - Quick notes that need to be processed
99_Archive/         — Retired, superseded, or stale content
```

**Key rules:**

- **No loose notes at vault root.** Everything belongs in a folder. The only exceptions are hub/index notes and the `CLAUDE.md` context file.
- **Subfolders are earned, not pre-created.** Only add them when a folder has 10+ notes and a clear grouping emerges.
- **Index notes for big sections.** Any folder with 5+ notes should have an overview note that links to its contents.
- **One canonical home.** Every note lives in exactly one folder. Cross-references happen through backlinks, not copies.
- **Archive aggressively.** If something is done, obsolete, or hasn't been touched in a year, move it to `99_Archive/`.

#### Example: A Homelab Vault

A sysadmin managing a multi-site homelab might organize servers by site (HQ, remote sites) and services by application (DNS, monitoring, media, VoIP). The structure makes it obvious where to find things:

```
02_Servers/
├── Overview.md              ← Infrastructure command center
├── Server IP Addresses.md   ← Master IP list
├── HQ/                      ← Servers at primary site
│   ├── server1.hq.example.com.md
│   ├── server2.hq.example.com.md
│   └── ...
├── Remote/                  ← Servers at remote sites
│   └── server1.remote.example.com.md
├── Services/                ← One subfolder per service
│   ├── AdGuard/
│   ├── Graylog/
│   ├── Plex/
│   ├── Ansible/
│   └── ...
└── Archive/                 ← Deprecated servers/configs
```

---

### Frontmatter Standards

Every note gets YAML frontmatter that makes it queryable. This is what powers Dataview and gives the vault its database-like qualities.

#### Universal fields (every note):

```yaml
---
type: server | service | device | project | troubleshooting | reference | index
status: active | planning | resolved | deprecated | on-hold | complete
tags: [category/subcategory]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

#### Domain-specific fields by note type:

**Server notes** add `hostname`, `ip`, `site`, `os`, `role`. **Service notes** add `service`, `category`, `host`, `port`, `url`. **Project notes** add `priority`, `domain`, `due`. **Troubleshooting notes** add `system`, `severity`, `resolved`, `resolution-date`. **Device notes** add `device-type`, `brand`, `model`, `location`.

The key insight: you don't need to define every possible field upfront. Start with the universal fields and add domain-specific ones as patterns emerge. The frontmatter schema is a living document that evolves with your vault.

**When in doubt about `type`:** ask yourself what you'll be doing when you need this note. Looking something up → `reference`. Tracking changes over time → `log`. Navigating to other notes → `index`. Following steps → `runbook`.

---

### The CLAUDE.md File

This is the heart of the AI integration. It sits at the vault root and serves as the AI's bootstrap context — a dense, scannable document that tells the AI everything it needs to know about you, your environment, and how to work with you.

Place it at vault root so Claude Code auto-loads it. For Claude Desktop with MCP, set a memory instruction to read it at session start. For other AI tools, paste it at the beginning of a chat.

#### What to include:

```markdown
# Context for AI Sessions

## Who I Am

- Name, role, location
- Professional background
- Key projects and responsibilities

## How to Interact with Me

- Preferred tone (peer-to-peer, formal, casual)
- Formatting preferences
- Things to avoid (disclaimers, oversimplification, etc.)

## Environment Overview

- Infrastructure summary (sites, servers, key services)
- Network topology highlights
- Key tools and conventions

## This Vault

- Folder structure summary
- Key reference notes (with [[backlinks]])
- Vault conventions (frontmatter, tags, naming)

## Glossary

| Term               | Meaning                |
| ------------------ | ---------------------- |
| Internal shorthand | What it actually means |

## Active Projects

- Current work in progress
- What's on hold and why

## Session Protocol

### At Session Start

1. Read this document
2. Read the Best Practices doc for current conventions
3. Read the relevant area's index note

### At Session End

- Update any notes that changed
- Update CLAUDE.md if projects/infrastructure/preferences changed
```

**Golden rule:** dense but scannable. The AI reads it in full at the start. If it's too long, it loses relevance in longer conversations. Aim for 400–800 lines max. Anything that doesn't fit goes in the relevant domain folder as a dedicated note.

**The glossary is critical.** Every environment has internal shorthand — server nicknames, site codes, service abbreviations, domain names. A glossary lets you say "check the DNS config on Kibbe" and the AI immediately knows you mean `kibbe.er.802ski.com` at your seasonal remote site.

---

### Hub and Dashboard Pattern

The vault uses a two-tier navigation system:

**Dashboard** (vault root) — a live overview of the entire vault using Dataview queries. Shows open issues, active projects, recent activity, vault health (missing frontmatter, orphaned notes, stale content). This is what you open to see the big picture.

```markdown
## Vault Essentials

- [[Vault Best Practices]] — How this vault is organized
- [[Homelab Hub]] — Infrastructure navigation
- [[Master To-Do]] — Task list

## Needs Attention

### Open Troubleshooting Issues

(Dataview query: all troubleshooting notes where resolved != true)

### Active Projects

(Dataview query: all project notes where status = active or planning)

## Vault Health

### Notes Missing Frontmatter

(Dataview query: notes without a type field)
```

**Hub notes** for major areas — provide focused navigation for a specific domain. A Homelab Hub links to servers, services, recent work, and key reference docs. An Overview note inside each major folder acts as the "table of contents" for that area.

The pattern: **Dashboard → Hub → Index/Overview → Individual notes**. Three clicks maximum from the dashboard to any note in the vault.

---

### Backlinks as Connective Tissue

Obsidian's `[[wikilinks]]` are the single most powerful feature for a knowledge base. They create a navigable graph between notes that both you and the AI can traverse.

**Core rules:**

- Link to specific notes, not folders: `[[adguard1.hq.example.com]]` not `02_Servers/`
- Link bidirectionally: server notes link to their services, service notes link back to their server
- Every troubleshooting note links to the affected service/server
- Decision logs link to the project or service that drove the decision
- Index notes link to everything they index

**Ghost links are fine.** `[[Plex]]` can exist before the target note does. When you create the note later, the link becomes active automatically.

**Let the AI build connections for you.** One of the most powerful uses of an AI-connected vault is asking it to audit for missing connections — find thematic overlaps between notes that should be linked but aren't. A single session can add dozens of meaningful backlinks you wouldn't have thought to create.

---

### Note Quality Tiers

Not every note needs to be polished. The biggest enemy of a useful knowledge base is perfectionism that prevents capture. Use quality tiers to set expectations:

**Tier 1 — Stub** (acceptable for capture)

- Has frontmatter with at least `type`, `tags`, `created`
- Has a title and 1–2 sentences or a link dump
- Has at least one backlink

**Tier 2 — Working Note** (target for most notes)

- Full frontmatter for its type
- Organized with headers
- Backlinks to related notes
- Content is accurate and useful

**Tier 3 — Reference Quality** (for key infrastructure/index notes)

- Everything in Tier 2
- Tables, code blocks, callouts where appropriate
- Regularly updated
- Part of a Dataview query somewhere

A rough note with frontmatter and one backlink beats a perfect note you never write.

---

### Best Practices Document

The vault itself needs a canonical reference for how notes should be structured. This is a living document that covers: guiding principles, folder structure, frontmatter standards, tag taxonomy, backlink conventions, file naming conventions, Dataview query library, callout usage, and review cadence.

**It serves two audiences:** you (when you're not sure where to put something) and the AI (when it needs to follow your conventions for edits).

Include a **review cadence table** that specifies how often different parts of the system should be checked:

| What                | How often                   | How                                                   |
| ------------------- | --------------------------- | ----------------------------------------------------- |
| CLAUDE.md           | Every session (if relevant) | Update if infrastructure/projects/preferences changed |
| Best Practices doc  | Quarterly                   | Re-read; update any practices that changed            |
| Dashboard queries   | Monthly                     | Act on stale/orphaned notes                           |
| Frontmatter hygiene | Monthly                     | Run "missing frontmatter" query; fix 5–10 notes       |
| Archive sweep       | Quarterly                   | Move completed/stale content to archive               |

---

## Connecting AI via MCP

### What MCP Does

MCP (Model Context Protocol) is an open standard that lets AI assistants interact with external tools and data sources. With the Obsidian MCP server running, Claude can:

- **Read** any note in the vault
- **Search** across all notes by content or frontmatter
- **Create** new notes with proper frontmatter
- **Move** notes between folders (preserving backlinks)
- **Update** frontmatter without touching content
- **Manage** tags across notes

This is fundamentally different from copy-pasting context into a chat window. The AI is working inside your knowledge base alongside you.

| Traditional AI Workflow                 | MCP-Connected Workflow                              |
| --------------------------------------- | --------------------------------------------------- |
| Copy-paste context at session start     | AI reads your vault automatically                   |
| Re-explain infrastructure every time    | AI already knows your servers, IPs, and services    |
| Notes and AI conversations are separate | AI reads, writes, and organizes your notes directly |
| Knowledge lives in chat history (lost)  | Knowledge lives in your vault (permanent)           |

### The AI Workflow

**Vault maintenance:** The AI reads the vault structure, identifies notes in wrong folders, proposes reorganization, and executes after approval. It uses `move_note` + `update_frontmatter` (not read-rewrite-delete) to preserve backlink integrity.

**Infrastructure documentation:** When auditing a server, the AI reads the existing server note, cross-references it with the cleanup backlog, and produces an updated note with current information and links to related docs.

**Troubleshooting with context:** When something breaks, the AI searches the vault for related logs, reads the affected service's documentation, checks the server note for recent changes, and references past incidents with similar symptoms.

**Session continuity:** At session end, the AI updates changed notes, bumps timestamps, and refreshes CLAUDE.md if anything structural changed. The next session picks up exactly where you left off.

### Session Protocol

Formalize the workflow in your CLAUDE.md:

**At session start:**

1. AI reads CLAUDE.md for context
2. AI reads the Best Practices doc for current conventions
3. If working on a specific area, AI reads its index/overview note

**During session:**

- Follow vault conventions for any edits
- Propose bulk changes before executing — human approves
- Use efficient operations (move, patch, update frontmatter) over read-rewrite-delete

**At session end:**

- Bump `updated` field on any edited notes
- Update the relevant folder's index note if structure changed
- Update CLAUDE.md if infrastructure, projects, glossary, or preferences changed

---

## Real-World Examples

### Example: Server Note

A server note documents a specific host with structured frontmatter and links to its services:

```yaml
---
type: server
status: active
hostname: server1.hq.example.com
ip: 192.168.1.9
site: hq
os: Ubuntu 24.04
role: spoke
tags: [homelab/server, homelab/site/hq]
created: 2026-03-12
updated: 2026-03-14
---
```

```markdown
# server1.hq.example.com

## Hardware / VM

| Item | Details |
| ---- | ------- |
| vCPU | 6       |
| RAM  | 8GB     |

## Docker Containers

| Container | Image               | Notes               |
| --------- | ------------------- | ------------------- |
| graylog   | graylog/graylog:7.0 | Log aggregation     |
| mongodb   | mongo:8.0           | Graylog metadata DB |

## Open Issues

- [ ] Remove stale packages via `apt autoremove`
- [ ] Clean up old kernel versions

## Related Notes

- [[Graylog]] — Primary service on this host
- [[Homelab Audit - Cleanup Backlog]]
```

### Example: Troubleshooting Note

```yaml
---
type: troubleshooting
status: resolved
system: ssh
severity: medium
resolved: true
resolution-date: 2026-03-10
tags: [troubleshooting, ssh, homelab]
created: 2026-03-10
---
```

```markdown
# SSH Blocking Troubleshooting

Checklist for when SSH access is blocked from a specific client.

## Quick Diagnosis

(verbose SSH command, what to look for)

## Checklist

1. fail2ban status
2. Firewall rules
3. TCP Wrappers
4. SSH config drop-ins

## Common Causes

| Cause                     | Symptom               | Fix                                     |
| ------------------------- | --------------------- | --------------------------------------- |
| fail2ban ban              | Sudden block          | `fail2ban-client set sshd unbanip <ip>` |
| Too many SSH keys offered | MaxAuthTries exceeded | Add `IdentitiesOnly yes` to ssh config  |

## Resolution Log

| Date       | Host | Cause         | Resolution              |
| ---------- | ---- | ------------- | ----------------------- |
| 2026-03-10 | pbx  | Self-resolved | Verified fail2ban clear |
```

### Example: Seasonal Server Lifecycle

For infrastructure that isn't always active, document the seasonal behavior directly in the server note:

```markdown
## Seasonal Lifecycle

Server stays running year-round because DNS and VPN must remain up.
Active occupancy: May through October.

### Offseason: what actually matters

- DNS service (always-on)
- VPN tunnel to primary site
- System monitoring

### Offseason: idle but harmless

- Home Assistant (low overhead, ready when needed)
- Container management UI

### Offseason: worth questioning if problematic

- Matter/Thread controllers — only useful with active devices
- MQTT broker — only useful if something is publishing
```

---

## Getting Started

Don't build the whole system at once. Here's a practical path:

1. **Install Obsidian** (free, [obsidian.md](https://obsidian.md)) and create a vault
2. **Create a basic folder structure** that matches how you think about your work
3. **Write a CLAUDE.md** with who you are, your environment, and how you want the AI to behave
4. **Install essential plugins**: Dataview, Templater, Linter
5. **Install the Obsidian MCP server** (free, [MCP-Vault](https://mcp-obsidian.org)) and connect it to Claude Desktop and/or Claude Code
6. **Start documenting as you work** — even rough notes with basic frontmatter are valuable
7. **Let the AI help you organize** — it can audit the vault, find missing connections, standardize frontmatter, and move misplaced notes

The system grows organically. Each note you add makes the AI more useful, and the AI helps you maintain and improve the vault as it grows.

---

## Tools and Plugins

| Tool                          | Role                         | Why It Matters                                     |
| ----------------------------- | ---------------------------- | -------------------------------------------------- |
| **Obsidian**                  | Knowledge base / note editor | Local-first, plain Markdown, powerful plugins      |
| **Obsidian MCP Server**       | Connects AI to the vault     | Read, write, search, move, tag notes via AI        |
| **Claude** (Desktop/Code/Web) | AI assistant                 | Reads CLAUDE.md, works inside vault directly       |
| **Dataview** plugin           | Vault querying               | Live dashboards from frontmatter metadata          |
| **Templater** plugin          | Note templates               | Consistent structure for every note type           |
| **Linter** plugin             | Auto-formatting              | Normalizes frontmatter, updates timestamps on save |
| **Tag Wrangler** plugin       | Tag management               | Rename/merge tags vault-wide                       |
| **Folder Notes** plugin       | Navigation                   | Folder click opens its index note                  |
| **Omnisearch** plugin         | Better search                | Full-text search across entire vault               |

Additional MCP servers extend the system. Connecting a Home Assistant MCP server lets the AI query device states and troubleshoot automations with full context from your vault's documentation. A Graylog MCP server lets it search logs while referencing your pipeline docs.

---

## Design Principles

1. **Findable over filed.** The goal is to find information fast — by search, by backlink, or by browsing. If a note is hard to find, the system is broken regardless of how neat it looks.

2. **One canonical home.** Every note lives in exactly one folder. Cross-references happen through backlinks, not copies.

3. **Frontmatter on everything.** Even a stub note with `type`, `tags`, and `created` is queryable. Without frontmatter, it's invisible to Dataview.

4. **Backlinks are the connective tissue.** Folders organize; backlinks relate. A note without backlinks is an island.

5. **Good enough today, better tomorrow.** A rough note with frontmatter and one backlink beats a perfect note you never write. Capture first, polish later.

6. **Keep it simple.** Don't over-engineer folder structures or tag hierarchies. If a distinction doesn't help you find things, it's noise.

7. **The vault is the source of truth, not the AI.** AI memory features are supplementary. Your files are authoritative.

8. **Human approves, AI proposes.** For bulk operations — moves, renames, restructuring — the AI lays out a plan and the human confirms before execution.

---

## What Not To Do

- **Don't create a separate "AI memory" vault.** That fragments your knowledge. Keep everything in one vault.
- **Don't let the AI auto-generate notes without review.** AI-created notes should be reviewed. The "Claude proposes, human approves" model prevents vault pollution.
- **Don't over-engineer the memory layer.** Vector databases, embedding search, RAG pipelines — these add complexity without clear benefit when you have a well-organized vault with good frontmatter and Dataview.
- **Don't store credentials.** No passwords, API keys, tokens, or secrets in any note the AI reads. Use a password manager.
- **Don't pre-create empty folders.** Structure should emerge from content, not precede it.
- **Don't try to document everything.** Document what you'd lose if you forgot it: decisions, configurations, troubleshooting solutions, architecture choices. Don't document things that are easily re-Googled.

---

## How the System Evolves

This system grows organically. It's not a one-time setup.

Over time:

- Index notes get enriched with cross-folder links
- The glossary grows with terms you use repeatedly
- Frontmatter schemas expand to cover new note types
- The CLAUDE.md reflects who you are _now_, not who you were when you wrote it
- Dataview queries surface patterns you didn't plan for
- The AI gets better at working with your vault as the structure matures

The signal that the system is working: you open a session with "continue with the Ansible migration" and the AI picks up exactly where you left off, with the right tone, without asking who you are or what you want.

---

## Contributing

Bug fixes and clear improvements are welcome — open a PR. For new features, please open an issue first to discuss before writing code. I'll merge fixes that are unambiguously correct, but make no guarantees on feature additions.

## License

This guide is released under the [MIT License](LICENSE). Use it however you want. Make it your own.

---

_Developed through real-world use managing a multi-site homelab with Obsidian, Claude, and MCP. March 2026._
