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
  - [Keeping the Tool List Lean](#keeping-the-tool-list-lean)
  - [The AI Workflow](#the-ai-workflow)
- [Processes and Skills](#processes-and-skills)
- [Tasks Live Outside the Vault](#tasks-live-outside-the-vault)
- [Working Across Machines](#working-across-machines)
- [Topics, Agents and Repos](#topics-agents-and-repos)
  - [Topics vs. Projects](#topics-vs-projects)
  - [Home-First Coordination](#home-first-coordination)
  - [Topic Agents](#topic-agents)
  - [Choosing a Model per Dispatch](#choosing-a-model-per-dispatch)
  - [Repo Layout](#repo-layout)
  - [Worktrees and Pull Requests](#worktrees-and-pull-requests)
- [Tooling: An Agent Workspace](#tooling-an-agent-workspace)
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

Memory drifts into facts if you let it. A correction like "use the failure channel for that alert" quietly picks up the channel IDs, the exceptions and the endpoint, and now the memory is a second copy of a vault note. One test keeps the line clear: **would you want this in your notes even if the AI didn't exist?** If yes, it's a fact. Write it to the note that owns it and cut the memory down to the rule plus a pointer ("rules and exceptions: vault **Monitoring** → Failure channel"). Write the test itself into the home `CLAUDE.md`, because the split you agree on once won't survive without it. An occasional audit helps too: merge duplicates, rewrite stale entries, and move facts out.

**Back up the memory store.** It's a folder of Markdown files in the AI client's config directory, so it usually sits outside your backups. A session-end hook that copies it into a read-only mirror folder in the vault puts it under the vault's backups for free. Give the copy a guard: if the source is missing its index or has far fewer files than usual, refuse to mirror, so a wiped store can't overwrite the backup. Mark the mirror as a backup, not a place to look things up.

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

### Keeping the Tool List Lean

Every connected MCP server costs context in every session, even when its tools load lazily: the client still lists every tool name. Servers pile up quietly. In one audit, about three quarters of a 1,500-name tool list came from four instances of one network-controller server, and five other servers hadn't been called in a month.

- **Measure before cutting.** The client's session transcripts record every tool call. A short script that counts calls per server, split into main-session and subagent calls, plus the date each was last used, turns "I think I use that" into numbers.
- **Remove what's unused**, after backing up each server's config so it's a one-command restore. Servers whose only use duplicates a better one (a second Home Assistant server called only for the time of day) go too.
- **Scope heavy servers to the agent that owns the domain.** Claude Code subagents can define MCP servers inline in their frontmatter (`mcpServers`). Those connect only while that agent runs, so the main session never sees their tools. See [Topic Agents](#topic-agents) and the [agent template](agent.md.example).
- **Write the definition once for every machine.** If agent files sync between machines, an inline server has to start on each of them: absolute paths to the runtime, and secrets fetched by a helper at spawn rather than inherited from a shell. Compare the per-machine configs before you merge them. Here the only difference was a bare `uv` vs. an absolute path.
- **Permission rules still apply.** Allow and deny rules match tool names, so a deny-list written for the old global server covers the agent's inline copy too.
- **Test from a fresh session, then on each machine.** Check that the main session no longer has the tools, then have the agent call a health check on every instance. On a headless host where the agent CLI can't authenticate over SSH, pipe a raw MCP `initialize` + `tools/call` into the exact inline command instead. That proves the server half there, and the first real task in a thread on that host proves the rest.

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

## Topics, Agents and Repos

The vault answers "what is true." This section is about the other half: where AI sessions run, how work spanning several domains gets split up, and where the code lives. It assumes Claude Code, which loads `CLAUDE.md` files by directory and supports subagents, but the shape carries over to other agent tools.

### Topics vs. Projects

Work falls into two kinds of home:

- A **topic** is an ongoing operational domain with no single directory: networking, the NAS, home automation, the PBX, even non-technical areas like insurance enrollment. It never finishes, and its work fans out across many repos, hosts and services.
- A **project** is a specific artifact: a repo where 90% of a session's work happens inside one directory, with a finish line or at least a scope boundary.

Each topic gets a directory with nothing but a `CLAUDE.md` in it:

```
~/cc/
  CLAUDE.md          ← the topic system itself: index, create/retire/audit workflows
  network/CLAUDE.md
  nas/CLAUDE.md
  homeassistant/CLAUDE.md
  workflows/CLAUDE.md ← how the AI work itself is organized
  ...
```

A topic `CLAUDE.md` is **thin and vault-forward**: which vault notes matter, where things are checked live (which host to run diagnostics from, which MCP server covers which site), the procedures and gotchas unique to that domain, and a dated history of corrections. It does not restate infrastructure facts; it points at the notes that own them.

**The test:** "Is there one repo where I'll spend 90%+ of this session?" Yes → project. No → topic. Both can coexist: a `media` topic for operating the media stack, and a `docker-stacks` repo for editing its compose files.

Keep the topic system itself documented in its root `CLAUDE.md`: a table of topics, a "create a new topic" workflow (make the dir, search the vault, write a thin `CLAUDE.md`, add it to the table, commit), a "retire a topic" workflow, and an audit command that checks every topic file is tracked in your dotfiles. When a session's work doesn't fit any existing topic, the wrap-up asks whether it deserves one.

### Home-First Coordination

The first version of this treated each topic directory as a **launch point**: open a session in `~/cc/network/` to do network work. Two months of use killed that:

- Real work rarely stays in one domain. "Why can't the camera reach the NAS?" is network, NAS and home automation at once.
- Memory is keyed by launch directory, so every topic grew its own isolated memory store and the same correction got saved in several places. (Fix: one shared memory pool that every session reads and writes.)
- Nobody launched sessions from the dedicated "coordinator" directory that was supposed to orchestrate across topics. Every dispatch came from the home directory anyway.

What replaced it is **home first**. Every session starts in the home directory. When work enters a topic, the session reads that topic's `CLAUDE.md` and does the work *inline*, so you can steer as it goes. A dedicated topic session is still fine for a long single-domain push, but it's the exception.

The catch with home-first is that one session now holds every risky tool for every domain. Two guardrails compensate: **ask-first permission rules** on every MCP tool that changes state (firewall writes, service calls, deletes, sends), and an **auto-mode classifier configuration** that names your production hosts so the AI treats them accordingly, with a narrowly-scoped allow rule for read-only diagnostics.

### Topic Agents

Subagents are for the work that *doesn't* need steering. They start cold, can't be redirected mid-task, and cost more than doing it inline, so they earn their place in three cases:

| Work shape | How |
| --- | --- |
| Interactive, exploratory, or likely to change things | Inline in the home session, after reading the topic `CLAUDE.md` |
| Parallel investigation, noisy evidence, cross-topic "what depends on X", audits | Home session dispatches topic agents |
| Well-specified repo change (spec in hand, PR at the end) | Home session dispatches that repo's project agent |

Add an agent only when a topic *repeatedly* needs parallelism, evidence kept out of the main context, or a tighter tool scope — not one per topic. Three agents covered nine months: one topic agent (networking) and two project agents (the configuration-management repo and the container-stacks repo).

Each agent definition follows the same pattern ([example](agent.md.example)):

- **Reads its topic `CLAUDE.md` first, every time**, and follows its pointers into the vault for any fact it relies on.
- **Holds only its domain's tools**, plus read-only vault access. The network agent gets the network controllers and the log server; it doesn't get Home Assistant. Where a domain's servers are large, define them inline in the agent so they don't load anywhere else (see [Keeping the Tool List Lean](#keeping-the-tool-list-lean)). The rule that results: if the main session wants that domain's data, it dispatches the agent.
- **Is a delegate, not an authority.** Facts live in the vault, procedures in the topic file, conflicts go to you. The agent never writes to the vault or any `CLAUDE.md`; it proposes.
- **Defaults to read-only.** It changes state only when the brief names that specific change on that specific target. "Investigate and fix" is not authorization for anything destructive.
- **Never uses `sudo`** unless briefed to. (Learned on the first real run: each denied sudo attempt mailed a security report.)
- **Returns a fixed-shape report**: Answer, Evidence, Changes made, Conflicts, Proposed doc updates, Open questions.

The fixed report is what makes the coordinator's job possible. Every brief states the question, the hosts or sites in scope, and the change authorization (unstated means read-only). Independent agents run in parallel; dependent ones run in sequence with the earlier report passed forward. The coordinator then cites which agent established each claim, passes every reported Conflict to you verbatim, and collects all Proposed doc updates into one list for approval at the end.

**The coordinator holds no facts either.** It would be tempting to make the orchestrating session the authority over every topic. Don't: that's one more place for facts to drift. The coordinator decomposes, dispatches, synthesizes and surfaces — nothing else.

**Project agents** can edit, but only in a worktree on a branch they don't push, and they never run deployments or playbooks unless the brief authorizes that exact run. They hand back the exact commands for you to run instead. The blast radius of a wrong playbook run is the reason, not distrust of the edit.

One more agent rule that came from a real false finding: **absence of evidence from an MCP tool is not evidence.** Before an agent reports "no rule exists" or "X isn't configured," it confirms through a second path (the raw API, another tool, the UI-equivalent endpoint).

### Choosing a Model per Dispatch

Set the model and effort for each dispatch from the shape of the work, not from the agent's default:

| Work shape | Model / effort |
| --- | --- |
| Mechanical read-only sweeps: inventory greps, "which hosts have X", log pulls, page fetch + summary | Fast, cheap model, low effort |
| Repo change with a written spec (the agent just executes it) | Top model, medium effort |
| Diagnosis with no known answer, plans, security review, anything touching firewall policy or secrets, reviewing another agent's output | Top model, default effort |
| The top model has made two real attempts and is still stuck | A specialist model, only with your approval for that one dispatch |

Keep the cheap model on read-only work: it tends to burn tokens retrying edits to get past tests. And escalate instead of trusting: if a cheap-model report is thin, contradicts itself, or its Conflicts don't add up, re-run that slice on the top model before synthesizing.

### Repo Layout

Code gets the same "one canonical home" rule as notes:

```
~/repos/
  projects/     ← repos you own: one CLAUDE.md each
  third-party/  ← clones of other people's repos; never mixed with your own
  archive/      ← finished, abandoned, or superseded; parked, not deleted
  local/        ← machine-local repos with no remote
  worktrees/    ← hand-made git worktrees: worktrees/<repo>/<branch>
```

- **A `CLAUDE.md` in every owned repo**, plus one in `~/repos/projects/` holding the project inventory and how the repos relate (which repo deploys which, which MCP server powers which vault). The vault's repo note is a quick-reference copy that says so.
- **Third-party code gets a security review before it runs** — a process note with a fixed verdict format, re-run when an update touches dependencies, entitlements or install scripts. Mainstream vendor software gets a lighter settings-only review.
- **Every script and config file carries a header** naming the vault note that documents it and the repo path where it's tracked, so an edit on a remote host can find its source of truth.
- **Archive, don't delete — but push first.** Moving repos to `archive/` once stranded unpushed local commits there; check `git status` and unpushed commits before parking anything.

### Worktrees and Pull Requests

The deployable branch of an infrastructure repo has to stay deployable: playbooks sometimes get run against whatever is checked out. So any change past a one-liner happens in a **worktree created before the first edit**, on its own branch. Worktrees also let two agents work in one repo at once, say an audit reading `main` while a fix lands on a branch.

| Situation | Worktree? |
| --- | --- |
| Config-management or deployment repos, anything past a one-line commit | Yes |
| Multi-session workstreams | Yes — a durable branch a quick fix can't block |
| Two agents in one repo | Yes |
| Read-only investigation, doc-only edits, one-line fixes | No |

Gitignored files (`.env`, vault passwords) don't follow into a new worktree; a small `worktree-setup.sh` that symlinks the files listed in a checked-in manifest fixes that, and an agent-workspace tool can run it automatically on worktree creation.

Pull requests got a few rules from things that went wrong:

- **Finish before opening.** If you merge fast, commits pushed after the PR opened get lost. Follow-ups go in a new PR.
- **No stacked PRs.** PRs "merged" into a parent branch never reached `main`. One PR per change, against `main`.
- **Squash-only with branch auto-delete**, set on every owned repo, so merged branches don't pile up.
- **Clean up in the same session the merge happens**: confirm the local tip equals the PR head and the worktree is clean, then remove the worktree, delete the branch, and fast-forward `main`. A clone left sitting on a merged branch quietly falls behind.
- **Don't strand commits at wrap-up.** Work that's committed but not pushed and PR'd isn't done.

---

## Tooling: An Agent Workspace

Everything above runs in a terminal, but by late 2026 the day-to-day surface became an **agentic development environment (ADE)**: an app built around agent threads rather than around an editor or a shell. This guide's setup uses [T3 Code](https://github.com/pingdotgg/t3code) (open source, MIT). It replaced a terminal-multiplexer workspace and then a worktree-centric agent manager; the reasons it won are below, along with the setup decisions that made it safe to use and the gotchas that cost time.

### What it is

T3 Code runs **one server per machine** that drives the agent CLIs through their SDKs. For Claude, that's your own `claude` binary on your own subscription, so your `settings.json` permission rules, hooks, `CLAUDE.md` files, skills and MCP servers all apply exactly as in the terminal. Desktop, web and mobile apps are all clients of that server and show the same threads.

That last part is the point. An **always-on headless machine** (a small desktop that logs in automatically) is the main host, running the server as a login service. The laptop runs the desktop app for its own local work and can open the host's threads too; the phone and tablet reach the host from anywhere. You start a long investigation at the desk and check on it, approve a tool call, or steer it from the phone.

### How it maps onto the rest of this system

- **Projects.** The home directory is one project — the front door, where home-first sessions start. Each owned repo is its own project, for worktree threads and git/PR state. Third-party clones get none.
- **Worktree threads.** A task that needs isolation gets a worktree thread: the ADE creates the worktree, names the branch, and cleans it up per its own rules. Hand-made worktrees still go under `~/repos/worktrees/`; never put one inside the ADE's own worktree folder, because it treats anything there with no thread as an orphan, one click from deletion.
- **Worktree setup, declared in the repo.** A small checked-in project file (`t3.json`) declares the `worktree-setup.sh` script to run on worktree creation, synchronously, so the agent doesn't start until the gitignored secrets are linked.
- **PRs linked to threads.** Each PR a thread opens is linked to it, the thread shows its checks and review state, and it settles when the PR merges. The default merge method matches the repos' squash-only setting.
- **Memory.** Threads rooted in a repo still load the home `CLAUDE.md` (it's read up the tree) but not the home memory store, which is keyed by launch path. The home `CLAUDE.md` tells them to read and write that store explicitly.
- **Handing work to another machine** is still the [handoff note](#working-across-machines). The ADE can link environments so an agent on one machine starts threads on another; that was tried and dropped in favor of starting threads by hand on the target, which was simpler and needed no extra exposed service.

### Setup decisions

The tool got a [third-party security review](#repo-layout) before it ran, and the verdict was "safe with caveats" — the caveats all being defaults:

| Default | Changed to | Why |
| --- | --- | --- |
| Agent permission mode: full access (bypass permissions) | **Auto** | The classifier and ask-first rules from [Home-First Coordination](#home-first-coordination) only work if they're consulted |
| New remote devices connect without approval | **Approval required on a trusted device** | Taking over the ADE's cloud account then isn't enough to drive your machine |
| Telemetry on | **Off** | Set in the service's own environment file: a login service never reads your shell profile |
| Cloud relay with a tunnel to the host | **Publish-only** relay (push notifications only), phone over Tailscale, laptop over SSH or the home VPN | No third-party tunnel terminating TLS in front of a machine that can run agents |

**Trust model, stated plainly:** an approved device can do anything the desktop can — run agents, change a thread's permission mode, approve tool calls, open terminals. Keep the device list short and review it.

Each update gets a **delta review** against the last reviewed tag with a fixed watch list: the default permission mode, setting defaults, telemetry gating, network exposure code, new egress hosts, entitlements, and the release notes. A small script that diffs your settings files against the current defaults catches defaults that moved underneath you.

### Gotchas worth knowing in advance

- **No shell environment.** A login service and a Dock-launched app don't load `.zshrc`, so anything that relied on exported variables breaks: MCP tokens, `SSH_AUTH_SOCK`, `PATH`. The durable fix is to stop depending on the environment: each MCP server fetches its own secret from the password manager through a small helper (with a short-lived keychain cache), commit signing goes through the password manager's signing program instead of the agent socket, and the agent CLI is configured by absolute path. Servers started with empty tokens can also get your IP banned by services that rate-limit failed logins.
- **The agent's shell is your login shell.** Without its own setting, the agent's shell tool runs your login shell, aliases included, so `ls`, `cat` and `diff` might be `eza`, `bat` and `delta`, and the agent loses time working around them. Setting the agent's shell variable in `.zshrc` doesn't help, because the ADE never reads it. Set it in the agent's per-machine managed settings instead, not in a settings file synced to machines where that path doesn't exist. Then **verify by asking the agent** to print its shell. Running the check in the ADE's terminal drawer shows your own shell, which is supposed to stay as it is.
- **macOS privacy prompts on a headless host.** The first file access to a protected location (iCloud Drive, where the vault lives) raises a permission prompt nobody can see, and the read just hangs. The grant is tied to the binary's *path*, and every update installs to a new path, so it re-prompts after each update. Routine: update, start a test thread that reads the vault, screen-share in and click Allow. On the laptop, the desktop app needed Full Disk Access for the password manager CLI to work at all.
- **Keychain over SSH.** A non-interactive SSH session can't open the login keychain, so CLIs that store tokens there (like `gh`) look logged out over SSH while working fine in a thread. Check from a thread, not over SSH.
- **TUI features don't exist.** The SDK doesn't run Claude Code's terminal UI, so a custom status line never runs; use the ADE's own usage view. Some slash commands behave differently.
- **Custom URL schemes don't open.** Links like `obsidian://` render but do nothing, because the chat only allows web and mail schemes. Until that changes, the AI gives note names and URIs in a form you can paste into a launcher, rather than links.
- **Monitor the right endpoint.** The server's `/health` returns 200 for anything; a push monitor that fetches the environment descriptor and checks for the host's label tests the whole path.

### Trade-offs

What you give up is Claude Code's own TUI: the status line, some slash commands, and the terminal muscle memory. What you get is one set of threads across every device, worktrees and PRs that are first-class objects instead of directories you track yourself, notifications when an agent needs you, and the phone as a real control surface rather than a read-only window. For a home-first workflow where the human steers and agents do the noisy work in parallel, that trade was worth it.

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
| **T3 Code**                   | Agent workspace (ADE)        | Threads, worktrees and PRs across desktop and phone |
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
- A periodic audit of the AI setup itself (context size per `CLAUDE.md` section, memory duplicates and stale entries, MCP tool calls per server) turns "it feels slower" into a short list of moves. Procedures needed only sometimes become skills, and facts go to their notes
- The AI gets better at working with your vault as the structure matures

The signal that the system is working: you open a session with "continue with the Ansible migration" and the AI picks up exactly where you left off, with the right tone, without asking who you are or what you want — and, when the note it picks up from is out of date, it notices before acting on it.

---

## What Changed Since March

For readers of the original guide, the changes in one place:

- **Truth model.** The vault is the designated home, not infallible. Verify checkable facts against live state; ask the human on conflicts. ([section](#trusting-the-vault-and-when-not-to))
- **Layered context.** Multiple CLAUDE.md files plus file-based AI memory, held together by "one fact, one home." AI memory is now used, but only for behavioral feedback, with facts moved out to the vault and the store mirrored into it for backup. ([section](#layered-context-one-fact-one-home))
- **CLAUDE.md is leaner.** Pointers, not copies; dated, attributed decisions.
- **Processes, skills and hooks.** Repeated workflows became process notes with trigger phrases and run logs; the critical ones became skills; must-hold rules became hooks. ([section](#processes-and-skills))
- **Tasks moved out.** The Markdown to-do list was retired for a real task manager. ([section](#tasks-live-outside-the-vault))
- **Multi-machine handoff.** A per-machine inbox note in the vault. ([section](#working-across-machines))
- **Topics, agents and repos.** Thin topic `CLAUDE.md` files, home-first sessions, a few scoped read-only-by-default agents with a fixed report format, per-dispatch model choice, and repo/worktree/PR rules. ([section](#topics-agents-and-repos))
- **An agent workspace.** T3 Code on an always-on host, reachable from every device, with hardened defaults and a per-update review. ([section](#tooling-an-agent-workspace))
- **A lean tool list.** Unused MCP servers removed after measuring calls per server; the largest ones scoped to the agent that owns them. ([section](#keeping-the-tool-list-lean))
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
