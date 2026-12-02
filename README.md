# Building a Personal Knowledge Base with Obsidian and AI

A practical framework for turning Obsidian into a persistent, AI-connected knowledge base — designed for sysadmins, homelabbers, and anyone managing complex infrastructure who's tired of re-explaining themselves to AI every session.

> **Revised December 2026.** The original guide (March 2026) described the system after its first few weeks. This revision folds in nine months of daily use: what held up, what broke, and what got added. The short version is in [What Changed Since March](#what-changed-since-march).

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
- [Layered Context: One Fact, One Home](#layered-context-one-fact-one-home)
- [Trusting the Vault (and When Not To)](#trusting-the-vault-and-when-not-to)
- [Connecting AI via MCP](#connecting-ai-via-mcp)
  - [What MCP Does](#what-mcp-does)
  - [Surgical Edits and Sync Hazards](#surgical-edits-and-sync-hazards)
  - [The AI Workflow](#the-ai-workflow)
- [Processes and Skills](#processes-and-skills)
- [Tasks Live Outside the Vault](#tasks-live-outside-the-vault)
- [Working Across Machines](#working-across-machines)
- [Session Protocol](#session-protocol)
- [Real-World Examples](#real-world-examples)
- [Getting Started](#getting-started)
- [Tools and Plugins](#tools-and-plugins)
- [Design Principles](#design-principles)
- [What Not To Do](#what-not-to-do)
- [How the System Evolves](#how-the-system-evolves)
- [What Changed Since March](#what-changed-since-march)

---

## The Problem

Every conversation with an AI assistant starts from zero. You explain your infrastructure, re-describe your network topology, clarify your naming conventions, and remind it about decisions you made last week.

The built-in memory features in ChatGPT and Claude help a little, but on their own they store arbitrary snippets without structure. There's no hierarchy, no organization, and no way to know what the AI actually remembers. You end up with an AI that sometimes recalls your dog's name but forgets your entire DNS architecture.

If you manage a homelab, a business, or any complex system, this context tax is enormous. You're spending 20% of every session just getting the AI back up to speed.

## The Core Idea

**Stop relying on AI memory. Build your own.**

Turn Obsidian into an externalized memory that you control — structured, queryable, and directly accessible to AI. Your notes become the AI's context. Because you control the files, the context is structured the way you think, and you can always see exactly what the AI is working from.

Instead of feeding context to the AI, you put the AI inside your knowledge base.

One correction to the March version, which said the vault context is "always accurate, always current." It isn't. A vault drifts like any other documentation, and an AI that trusts it blindly will confidently act on a note that went stale weeks ago. The vault is the *designated home* for durable knowledge, not an oracle. How to handle that is covered in [Trusting the Vault](#trusting-the-vault-and-when-not-to).

## Why Obsidian

- **Plain Markdown files** — no vendor lock-in, no proprietary format, works in any editor
- **Local-first** — your data lives on your machine, syncs however you want (iCloud, Syncthing, Obsidian Sync, Git)
- **`[[Wikilinks]]`** — create a navigable knowledge graph between notes
- **Dataview plugin** — query your notes like a database using frontmatter metadata
- **Plugin ecosystem** — templating, linting, tag management, kanban boards
- **AI-compatible** — plain text files that any AI tool can read directly, and that an AI with shell access can `grep` when the MCP search isn't enough

The closest alternative is Notion, but as a proprietary database it's significantly harder to inject as structured context into AI tools.

---

## The Framework

### Vault Structure

Organize by domain, with numbered top-level folders. The numbering keeps things in a predictable order when browsing.

```
00_Resources/       — Templates, references, vault meta docs (standards, change log)
01_Network/         — Networking, DNS, VPN, security
02_Servers/         — Servers by site, services by app
03_Devices/         — Personal devices, electronics
04_Automation/      — Home automation, scripts, scheduled jobs
05_Projects/        — Active and completed projects
  └── Development/  — Code projects, tools
06_Logs/            — Lab journal, troubleshooting logs, incident write-ups
07_Apps/            — Software, licenses, configurations
08_AI/              — AI tools, MCP servers, and the AI's own operating notes
  └── Processes/    — Standing process definitions (trigger → rules → guardrails)
09_Configurations/  — Per-device setup references (each subfolder has a 00_Index)
10_Personal/        — Recreation, cooking, family, finance
20_Development/     — Code, repos, dev environment
88_Incoming/        — Quick captures and stubs; the AI processes them and empties the folder
90_Working_Notes/   — Scratch space and drafts; excluded from every automated process
99_Archive/         — Retired, superseded, or stale content
```

Two folders earned their place since March:

- **`08_AI/`** holds everything about how the AI works with you: MCP server notes, process definitions, cross-machine handoffs, setup quirks. Without it, that material sprawls across `07_Apps` and `20_Development` and the AI can't find its own instructions.
- **`90_Working_Notes/`** is the one place automated processes never touch. Half-formed thinking needs somewhere to live that a vault audit won't "helpfully" normalize, link, or archive.

**Key rules:**

- **No loose notes at vault root.** Everything belongs in a folder. The only exceptions are hub/index notes and the `CLAUDE.md` context file.
- **Subfolders are earned, not pre-created.** Only add them when a folder has 10+ notes and a clear grouping emerges.
- **Index notes for big sections.** Any folder with 5+ notes should have an overview note that links to its contents.
- **One canonical home.** Every note lives in exactly one folder. Cross-references happen through backlinks, not copies.
- **Archive, don't delete.** Done, obsolete, or untouched for a year → move to `99_Archive/` with a `date_archived` field. Deletion is for genuine junk only, and the AI never deletes without explicit approval.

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
type: server | service | device | project | troubleshooting | reference | index | log | runbook | decision | process
status: active | planning | resolved | deprecated | on-hold | complete
tags: [category/subcategory]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

#### Domain-specific fields by note type:

**Server notes** add `hostname`, `ip`, `site`, `os`, `role`. **Service notes** add `service`, `category`, `host`, `port`, `url`. **Project notes** add `priority`, `domain`, `due`. **Troubleshooting notes** add `system`, `severity`, `resolved`, `resolution-date`. **Device notes** add `device-type`, `brand`, `model`, `location`. **Process notes** add `trigger`. Full schemas: [frontmatter-reference.md](frontmatter-reference.md).

The key insight: you don't need to define every possible field upfront. Start with the universal fields and add domain-specific ones as patterns emerge. The frontmatter schema is a living document that evolves with your vault.

**When in doubt about `type`:** ask yourself what you'll be doing when you need this note. Looking something up → `reference`. Tracking changes over time → `log`. Navigating to other notes → `index`. Following steps → `runbook`. Having the AI follow steps on a trigger phrase → `process`.

---

### The CLAUDE.md File

This is the heart of the AI integration. It sits at the vault root and serves as the AI's bootstrap context — a dense, scannable document that tells the AI who you are, how your environment is laid out, and how to work with you.

Place it at vault root so Claude Code auto-loads it when launched there. For Claude Desktop or claude.ai with MCP, add an instruction to read it at session start. For other AI tools, paste it at the beginning of a chat.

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
- MCP tool preference order (which tool for which edit)

## Glossary
| Term               | Meaning                |
| ------------------ | ---------------------- |
| Internal shorthand | What it actually means |

## Active Projects
- Current work in progress, each with a pointer to its project note

## Session Protocol
- Trigger phrases → process notes
- At session start / during / at end (see "Session Protocol" below)
```

A fill-in template is in [CLAUDE.md.example](CLAUDE.md.example).

**Golden rule: pointers, not copies.** The March guide said 400–800 lines. In practice the useful ceiling is lower — a few hundred lines — because every fact copied into CLAUDE.md is a second copy that will drift from the note that owns it. Keep the always-needed orientation here (who you are, the glossary, the handful of rules that must never be missed) and point at the owning note for everything else. If a section grows past a screenful, it probably wants to be its own note with a one-line link here.

**The glossary is critical.** Every environment has internal shorthand — server nicknames, site codes, service abbreviations, domain names, and the *old* names things had before you renamed them. A glossary lets you say "check the DNS config at camp" and the AI immediately knows you mean `dns1.camp.example.com` at your seasonal remote site, and that the `lake` hostnames in old notes are the same place.

**Date and attribute decisions inline.** "Stays on VLAN 10 by design (decided 2026-11-20)" tells a later session two things a bare statement doesn't: that it was deliberate, and how old the decision is. That's the difference between the AI "fixing" something you chose and leaving it alone.

---

### Hub and Dashboard Pattern

The vault uses a two-tier navigation system:

**Dashboard** (vault root) — a live overview of the entire vault using Dataview queries. Shows open issues, active projects, recent activity, vault health (missing frontmatter, orphaned notes, stale content). This is what you open to see the big picture. Example: [dashboard.md.example](dashboard.md.example).

**Hub notes** for major areas — provide focused navigation for a specific domain. A Homelab Hub links to servers, services, recent work, and key reference docs. An Overview note inside each major folder acts as the "table of contents" for that area.

The pattern: **Dashboard → Hub → Index/Overview → Individual notes**. Three clicks maximum from the dashboard to any note in the vault.

---

### Backlinks as Connective Tissue

Obsidian's `[[wikilinks]]` are the single most powerful feature for a knowledge base. They create a navigable graph between notes that both you and the AI can traverse.

**Core rules:**

- Link to specific notes, not folders: `[[adguard1.hq.example.com]]` not `02_Servers/`
- Link **both ways**: when the AI links A → B, it checks that B links back to A (in a Related section or inline). With a link-aware MCP server it can verify this instead of guessing.
- Every troubleshooting note links to the affected service/server and to any related past incidents
- Decision logs link to the project or service that drove the decision
- Index notes link to everything they index

**Ghost links are fine.** `[[Plex]]` can exist before the target note does. When you create the note later, the link becomes active automatically. An `88_Incoming/` folder is a good place for the AI to drop stubs for ghost links worth filling in.

**Let the AI build and audit connections.** Ask it to find thematic overlaps between notes that should be linked but aren't, and — once your MCP server supports it — to audit for unresolved links, orphans, and ambiguous links folder by folder. A single session can add dozens of meaningful backlinks and fix the broken ones a reorganization left behind.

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
- Regularly updated and verified against live state
- Part of a Dataview query somewhere

A rough note with frontmatter and one backlink beats a perfect note you never write.

---

### Best Practices Document

The vault itself needs a canonical reference for how notes should be structured. This is a living document that covers: guiding principles, folder structure, frontmatter standards, tag taxonomy, backlink conventions, file naming conventions, Dataview query library, callout usage, and review cadence.

**It serves two audiences:** you (when you're not sure where to put something) and the AI (when it needs to follow your conventions for edits).

**Give it a change log.** A separate "Standards Change Log" note, one dated line per change, answers "why does the vault do it this way?" months later and keeps the standards doc itself short.

Include a **review cadence table** that specifies how often different parts of the system should be checked. Each row works best as a [process note](#processes-and-skills) the AI runs on a trigger phrase, rather than a reminder you have to execute by hand:

| What                | How often                   | How                                                        |
| ------------------- | --------------------------- | ---------------------------------------------------------- |
| CLAUDE.md           | Every session (if relevant) | Session wrap-up proposes changes; you approve              |
| Incoming folder     | Weekly                      | AI completes stubs in place, then files them               |
| Dashboard queries   | Monthly                     | Act on stale/orphaned notes                                |
| Frontmatter + links | Monthly                     | Missing-frontmatter query + link audit; fix 5–10 notes     |
| Best Practices doc  | Quarterly                   | Re-read; update practices that changed; log the change     |
| Archive sweep       | Quarterly                   | Move completed/stale content to archive                    |

---

## Layered Context: One Fact, One Home

The March guide had one context file. By December there were several, and that's fine — as long as each fact has exactly one owner.

Claude Code reads `CLAUDE.md` files up the directory tree from wherever it's launched, and it keeps its own file-based memory. Combined with the vault, you end up with layers:

| Layer | What it owns | Example |
| --- | --- | --- |
| Home-directory `CLAUDE.md` | Things true for *every* session: machine identity, dotfiles rules, task-manager conventions, the session-start routine | "Run `uname -n` first; behavior differs by host" |
| Topic / repo `CLAUDE.md` | Procedures unique to one codebase or area | "Run the validate hook before committing compose files" |
| Vault `CLAUDE.md` | Who you are, the environment map, vault conventions, glossary | Sites table, folder structure, trigger phrases |
| Vault notes | Durable facts and decisions: topology, configs, incidents, rationale | The IP addressing standard, an incident write-up |
| AI memory | How the AI should work *with you*: corrections and confirmed preferences, each with the reason | "Number multiple questions — I reply '1. yes 2. no'" |

The rule that keeps this from turning into five drifting copies: **before writing more than a one-line pointer anywhere, decide which layer owns the fact, put it there, and point to it from everywhere else.** If a quick-reference table genuinely has to live in two places, the copy says so ("approximate — the vault note is authoritative").

**On AI memory.** The March guide treated built-in memory as something to avoid. File-based memory that you can read, edit and delete turned out to be useful for one specific job: behavioral feedback. "You did X, I wanted Y, here's why" doesn't belong in an infrastructure note, but it's exactly what stops the same correction from happening twice. Keep memory to one fact per file with a short index, record the *why* alongside the rule, and never let it hold facts about the world that the vault already owns. Memories go stale too: one that names a file, flag or command gets verified before anyone acts on it.

---

## Trusting the Vault (and When Not To)

The most important lesson since March: **the designated source of truth is not automatically a correct one.** Notes have sat wrong for weeks, describing a mechanism that had already changed underneath them. An AI that reads the vault and acts without looking will fail with complete confidence.

The working rule splits facts in two:

- **Checkable facts** — a file's contents, a command's output, a config value, a service's state, an IP assignment. Verify against live state before acting on them. The vault tells you where to look and what to expect; reality decides.
- **Non-checkable content** — decisions, rationale, incident narratives, "we tried X and it failed because Y." The vault is authoritative by default, because there's nothing else to check it against.

And when sources disagree — vault vs. a CLAUDE.md, vault vs. memory, vault vs. what the command just returned — **the AI stops and asks you which is true**, then fixes whichever document was wrong. It doesn't silently pick a side based on which file has the newer `updated` date. Quoting each source verbatim in that question matters: paraphrasing a conflicting line is how a correct ruling turns into the wrong edit.

Two refinements that paid off:

- **Know who wrote it.** Notes written by an earlier, weaker model — or in a hurry, by you — are wrong more often. If you switch models, record roughly when, and treat older AI-authored content as a reason to check harder (not as an automatic tiebreaker).
- **Close the loop in the same session.** When the AI finds a note is wrong, it fixes the note right then. When it completes items from a note's `- [ ]` checklist, it ticks them as it goes. Drift you notice and don't fix is drift the next session inherits.

---

## Connecting AI via MCP

### What MCP Does

MCP (Model Context Protocol) is an open standard that lets AI assistants interact with external tools and data sources. With an Obsidian MCP server running, Claude can:

- **Read** any note in the vault
- **Search** across all notes by content or frontmatter
- **Create** new notes with proper frontmatter
- **Patch** part of a note without rewriting the rest
- **Move** notes between folders, rewriting the links that would otherwise break
- **Update** frontmatter without touching content
- **Inspect links** — outgoing, backlinks, unresolved — and audit link health across a folder
- **Manage** tags across notes

This is fundamentally different from copy-pasting context into a chat window. The AI is working inside your knowledge base alongside you.

| Traditional AI Workflow                 | MCP-Connected Workflow                              |
| --------------------------------------- | --------------------------------------------------- |
| Copy-paste context at session start     | AI reads your vault automatically                   |
| Re-explain infrastructure every time    | AI already knows your servers, IPs, and services    |
| Notes and AI conversations are separate | AI reads, writes, and organizes your notes directly |
| Knowledge lives in chat history (lost)  | Knowledge lives in your vault (permanent)           |

The same pattern extends past the vault. A Home Assistant MCP server lets the AI check device states while reading your automation notes; a log server (Graylog, Loki) lets it search logs while reading your pipeline docs; a network-controller MCP lets it compare the firewall rules against the documented policy. The vault supplies the *intent*, the other servers supply the *live state*, and the AI reconciles them — which is exactly the verification loop from the previous section.

### Surgical Edits and Sync Hazards

Write a **tool preference order** into your CLAUDE.md so the AI always uses the narrowest tool for the job:

| Operation | Preferred tool | Fallback |
| --- | --- | --- |
| Edit note body | `patch_note` | read → full overwrite, only if the patch fails |
| Edit frontmatter only | `update_frontmatter` | — |
| Move / rename | `move_note` (link-aware; dry run first for big moves) | plain move without link rewriting |
| Check backlinks both ways | `get_note_links` | search |
| Link health | `audit_links` | — |
| Delete | `delete_note`, only with explicit approval | archive instead |

This matters more than it looks, because **your sync engine is part of the system.** Whole-file rewrites of a note that another machine is also editing produce `Note (1).md` / `Note 2.md` duplicates under iCloud. Moves into a brand-new folder have been observed to silently revert minutes later under iCloud for Windows — after the links pointing at the new path were already rewritten. Neither shows up in a single-machine test. Patch instead of overwrite, verify that a move stuck, and if you run the vault on several machines, test a move on each before trusting it.

Some clients also load MCP tools lazily, so the "advanced" tools aren't available until searched for. If that's your setup, put the exact tool-loading step in the session-start routine; otherwise the AI quietly falls back to read-and-rewrite.

### The AI Workflow

**Vault maintenance:** The AI reads the vault structure, identifies notes in wrong folders, proposes reorganization, and executes after approval — with link-aware moves and a link audit afterwards.

**Infrastructure documentation:** When auditing a server, the AI reads the existing note, checks it against the live host, and updates the note with what it actually found, flagging anything that conflicts with a recorded decision.

**Troubleshooting with context:** When something breaks, the AI searches the vault for related logs, reads the affected service's documentation, checks the server note for recent changes, and references past incidents with similar symptoms. Then it writes the fix up as an incident note linked to the affected service.

**Session continuity:** At session end, the AI proposes updates to changed notes, the standards doc and CLAUDE.md, and writes them once you approve. The next session picks up where you left off.

---

## Processes and Skills

The biggest addition since March. Anything you ask the AI to do more than twice should become a **process note**: a standing instruction set in `08_AI/Processes/` with a fixed structure.

```
Trigger      — the exact phrase that starts it ("Process my inbox")
Scope        — what it may touch, and nothing else
Rules        — how to categorize / decide / act
Guardrails   — what it must never do; which steps need approval
Output       — the summary it ends with
Run log      — one line per run, appended at the end
```

List each trigger phrase in CLAUDE.md with a link to its note. Now "start weekly review" or "audit 02_Servers" does the same thing every time, without re-explaining it — and when the process is wrong, you fix it in one place. The run log turns out to be valuable on its own: it shows what the previous run found and what changed since. A template is in [process.md.example](process.md.example).

Good candidates, from real use: inbox cleanup (propose moves, you approve, then file), incoming-folder processing, folder audits, weekly/monthly/quarterly reviews, a new-system checklist (DNS, firewall, monitoring, backups, docs), new-device onboarding, and third-party software security reviews.

**Skills** are the next step up for processes that should fire *without* a trigger phrase. Claude Code skills (and their equivalents elsewhere) are loaded based on their description, so a "new system checklist" skill runs when you mention deploying something, not only when you remember to invoke it. Keep the authoritative steps in the vault note and let the skill point to it — one fact, one home again.

**Hooks** close the gap that instructions can't. If a rule must hold on every vault write ("backlinks both ways, patch don't overwrite, never delete without approval"), a pre-tool hook can inject it into context on the first vault write of each session. That's more reliable than hoping the AI re-read the standards doc.

---

## Tasks Live Outside the Vault

The March dashboard linked to a `Master To-Do` note. That didn't last. A to-do list in Markdown has no due dates that alert you, no recurrence, and no phone notifications, so it quietly becomes a graveyard.

Tasks now live in a real task manager (Apple Reminders, driven from the CLI), and the vault holds the *context*. A reminder links to the note that explains it; a note's "next steps" section cites the reminder by ID and title. The old to-do note survives only as a pointer telling the AI not to add to it.

A few conventions that made AI-created tasks useful rather than noisy: no open-ended tasks (every one gets a date, and the AI asks for one if you didn't give it), a size estimate so the AI can tell when a week is already full, and the title plus ID when citing a task (IDs alone are invisible in most task apps).

---

## Working Across Machines

Once the vault and the AI run on more than one machine — a laptop, an always-on headless box, a Windows PC — some work will start on a machine that can't finish it. The answer is a **handoff note** in the vault: one inbox per machine, plus one for "anyone" and one for "the human."

```
- [ ] 2026-11-25 · from laptop · <what needs doing>. <why>. [[detail note]]
```

At session start, the AI identifies which machine it's on (`uname -n` or similar), reads that machine's inbox, and mentions open items before doing anything else. Closing an item means ticking it, appending what happened and where, and moving it to a Done log that gets pruned monthly. Items longer than a line get their own note and a link. Human-only actions (plug in a cable, click a GUI prompt) go to your inbox, not into a chat you'll lose.

Because the vault is the one thing every machine can write to, this beats chat history, email-to-self, or "remind me next time" by a wide margin. Edit it with patches, never whole-file rewrites (see [Sync Hazards](#surgical-edits-and-sync-hazards)).

---

## Session Protocol

Formalize the workflow in your CLAUDE.md:

**At session start:**

1. Identify the machine, and read its handoff inbox
2. Read CLAUDE.md for context (Claude Code loads it automatically)
3. Read the Best Practices doc for current conventions
4. Load any lazily-loaded vault tools
5. If working on a specific area, read its index/overview note

**During session:**

- Follow vault conventions for any edits; patch, don't rewrite
- Verify checkable facts against live state before acting on them
- On any conflict between sources, quote both and ask
- Propose bulk changes before executing — human approves
- Fix wrong notes and tick completed checklist items as you go

**At session end ("wrap up this session"):**

1. Review the conversation for every vault change: notes created, edited, moved, archived
2. Decide whether any of it belongs in the standards doc or CLAUDE.md (new conventions, infrastructure changes, project status, glossary terms)
3. Draft those updates, plus a change-log line
4. Present for approval, then write them and bump `updated`

Have the AI *offer* the wrap-up when a vault-heavy conversation is winding down; it's the step most often skipped.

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
updated: 2026-11-14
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

## Decisions

- Stays on the Servers VLAN even though it only talks to IoT devices (decided 2026-10-12; see [[Zero Trust Initiative]])

## Open Issues

- [ ] Remove stale packages via `apt autoremove`
- [x] Clean up old kernel versions ✅ 2026-11-14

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

Seasonal sites also explain a pattern worth a glossary entry: notes or tasks labelled "spring" are usually winter-deferred work for the seasonal site.

---

## Getting Started

Don't build the whole system at once. Here's a practical path:

1. **Install Obsidian** (free, [obsidian.md](https://obsidian.md)) and create a vault
2. **Create a basic folder structure** that matches how you think about your work
3. **Write a CLAUDE.md** with who you are, your environment, and how you want the AI to behave ([template](CLAUDE.md.example))
4. **Install essential plugins**: Dataview, Templater, Linter
5. **Install an Obsidian MCP server** and connect it to Claude Code and/or Claude Desktop. Prefer one with patch, link-aware move and link-inspection tools; [mcp-obsidian](https://github.com/Sub-lime-time/mcp-obsidian) (Python, the one this guide's vault runs on) and [MCP-Vault](https://mcp-obsidian.org) are two options.
6. **Start documenting as you work** — even rough notes with basic frontmatter are valuable
7. **Let the AI help you organize** — it can audit the vault, find missing connections, standardize frontmatter, and move misplaced notes
8. **Turn your second repeated request into a process note** — that's when the system starts compounding

The system grows organically. Each note you add makes the AI more useful, and the AI helps you maintain and improve the vault as it grows.

---

## Tools and Plugins

| Tool                          | Role                         | Why It Matters                                     |
| ----------------------------- | ---------------------------- | -------------------------------------------------- |
| **Obsidian**                  | Knowledge base / note editor | Local-first, plain Markdown, powerful plugins      |
| **Obsidian MCP Server**       | Connects AI to the vault     | Read, patch, search, move, link-check notes via AI |
| **Claude Code**               | AI assistant (primary)       | Layered CLAUDE.md, file-based memory, skills, hooks |
| **Claude** (Desktop/Web)      | AI assistant                 | Same vault via MCP when you're away from a terminal |
| **Dataview** plugin           | Vault querying               | Live dashboards from frontmatter metadata          |
| **Templater** plugin          | Note templates               | Consistent structure for every note type           |
| **Linter** plugin             | Auto-formatting              | Normalizes frontmatter, updates timestamps on save |
| **Tag Wrangler** plugin       | Tag management               | Rename/merge tags vault-wide                       |
| **Folder Notes** plugin       | Navigation                   | Folder click opens its index note                  |
| **Omnisearch** plugin         | Better search                | Full-text search across entire vault               |
| **Kanban** / **Excalidraw**   | Boards and diagrams          | Visual planning that still lives in the vault      |
| **A real task manager**       | Tasks with dates and alerts  | See [Tasks Live Outside the Vault](#tasks-live-outside-the-vault) |
| **A password manager**        | Secrets                      | Nothing sensitive ever goes in a note              |

---

## Design Principles

1. **Findable over filed.** The goal is to find information fast — by search, by backlink, or by browsing. If a note is hard to find, the system is broken regardless of how neat it looks.

2. **One fact, one home.** Every note lives in exactly one folder, and every fact lives in exactly one layer (vault, CLAUDE.md, memory). Everything else points to it.

3. **Frontmatter on everything.** Even a stub note with `type`, `tags`, and `created` is queryable. Without frontmatter, it's invisible to Dataview.

4. **Backlinks are the connective tissue.** Folders organize; backlinks relate. A note without backlinks is an island.

5. **Good enough today, better tomorrow.** A rough note with frontmatter and one backlink beats a perfect note you never write. Capture first, polish later.

6. **Keep it simple.** Don't over-engineer folder structures or tag hierarchies. If a distinction doesn't help you find things, it's noise.

7. **The vault is the designated source of truth — not an infallible one.** Your files outrank AI memory, but live state outranks your files for anything checkable. Conflicts go to the human.

8. **Human approves, AI proposes.** For bulk operations — moves, renames, restructuring, deletions — the AI lays out a plan and the human confirms before execution.

9. **Codify the second repetition.** The second time you explain a workflow, it becomes a process note.

---

## What Not To Do

- **Don't create a separate "AI memory" vault.** That fragments your knowledge. A second vault for a different *audience* is fine — a vault shared with a partner for household, health and property records earns its own boundary — but not one that exists only for the AI.
- **Don't let the AI auto-generate notes without review.** AI-created notes should be reviewed. The "AI proposes, human approves" model prevents vault pollution.
- **Don't let the AI act on a note without checking what it can check.** "The note says port 8080" is a hypothesis until something confirms it.
- **Don't copy facts between context files.** A second copy of the IP table in CLAUDE.md is a future conflict. Point to the note.
- **Don't over-engineer the memory layer.** Vector databases, embedding search, RAG pipelines — these add complexity without clear benefit when you have a well-organized vault with good frontmatter, Dataview, and an AI that can grep.
- **Don't rewrite whole files on a synced vault.** Patch. Concurrent whole-file writes become duplicate notes.
- **Don't keep tasks in Markdown.** Use something that has dates and alerts; link it to the vault.
- **Don't store credentials.** No passwords, API keys, tokens, or secrets in any note the AI reads. Use a password manager, and have scripts and MCP servers fetch their own secrets from it.
- **Don't pre-create empty folders.** Structure should emerge from content, not precede it.
- **Don't try to document everything.** Document what you'd lose if you forgot it: decisions, configurations, troubleshooting solutions, architecture choices. Don't document things that are easily re-Googled.

---

## How the System Evolves

This system grows organically. It's not a one-time setup.

Over time:

- Index notes get enriched with cross-folder links
- The glossary grows with terms you use repeatedly — and with the old names of things you renamed
- Frontmatter schemas expand to cover new note types
- Repeated requests become process notes, and the most important process notes become skills
- The CLAUDE.md reflects who you are _now_, not who you were when you wrote it — and gets *shorter* as facts move out to their owning notes
- Dataview queries surface patterns you didn't plan for
- The AI gets better at working with your vault as the structure matures

The signal that the system is working: you open a session with "continue with the Ansible migration" and the AI picks up exactly where you left off, with the right tone, without asking who you are or what you want — and, when the note it picks up from is out of date, it notices before acting on it.

---

## What Changed Since March

For readers of the original guide, the changes in one place:

- **Truth model.** The vault is the designated home, not infallible. Verify checkable facts against live state; ask the human on conflicts. ([section](#trusting-the-vault-and-when-not-to))
- **Layered context.** Multiple CLAUDE.md files plus file-based AI memory, held together by "one fact, one home." AI memory is now used, but only for behavioral feedback. ([section](#layered-context-one-fact-one-home))
- **CLAUDE.md is leaner.** Pointers, not copies; dated, attributed decisions.
- **Processes, skills and hooks.** Repeated workflows became process notes with trigger phrases and run logs; the critical ones became skills; must-hold rules became hooks. ([section](#processes-and-skills))
- **Tasks moved out.** The Markdown to-do list was retired for a real task manager. ([section](#tasks-live-outside-the-vault))
- **Multi-machine handoff.** A per-machine inbox note in the vault. ([section](#working-across-machines))
- **MCP tooling matured.** Patch-first editing, link-aware moves, link audits, and awareness of sync-engine failure modes. ([section](#surgical-edits-and-sync-hazards))
- **New folders.** `08_AI/` (with `Processes/`), `09_Configurations/`, and `90_Working_Notes/`; `88_Incoming/` is now processed by the AI on a schedule.
- **Session wrap-up** became a defined, approval-gated workflow.

---

## Contributing

Bug fixes and clear improvements are welcome — open a PR. For new features, please open an issue first to discuss before writing code. I'll merge fixes that are unambiguously correct, but make no guarantees on feature additions.

## License

This guide is released under the [MIT License](LICENSE). Use it however you want. Make it your own.

---

_Developed through real-world use managing a multi-site homelab with Obsidian, Claude, and MCP. First written March 2026; revised December 2026._
