# Frontmatter Reference

Suggested YAML frontmatter schemas for common note types. Start with the universal fields and add domain-specific ones as your vault grows.

---

## Universal Fields (every note)

```yaml
---
type: server | service | device | project | troubleshooting | reference | index | log | runbook | decision | journal | process
status: active | planning | resolved | deprecated | on-hold | complete
tags: [category/subcategory]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

---

## Server / Host Notes

```yaml
---
type: server
status: active | deprecated | seasonal
hostname: server1.hq.example.com
ip: 192.168.1.10
site: hq | remote | cloud
os: Ubuntu 24.04 | Windows Server 2022 | Unraid
role: primary | secondary | standalone
tags: [homelab/server, homelab/site/hq]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Service / App Notes

```yaml
---
type: service
status: active | planning | deprecated
service: service-name
category: dns | monitoring | media | automation | networking | security
host: "[[server1.hq.example.com]]"
port: 8080
url: http://service.hq.example.com
tags: [homelab/service, homelab/category/dns]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Device Notes

```yaml
---
type: device
status: active | retired | sold
device-type: phone | tablet | laptop | tv | audio | sensor
brand: Apple | Samsung | etc.
model: Model Name
location: home | office | mobile | storage
purchased: YYYY-MM-DD
tags: [device/apple, device/tv]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Project Notes

```yaml
---
type: project
status: planning | active | on-hold | complete
priority: low | medium | high
domain: homelab | personal | business | home-improvement
due: YYYY-MM-DD
tags: [project]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Troubleshooting / Incident Notes

```yaml
---
type: troubleshooting
status: resolved | open | workaround
system: affected-system-name
severity: low | medium | high | critical
resolved: true | false
resolution-date: YYYY-MM-DD
tags: [troubleshooting]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Decision Log Notes

```yaml
---
type: decision
status: active | superseded | reversed
impact: low | medium | high
review-date: YYYY-MM-DD
tags: [decision-log]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Reference Notes

```yaml
---
type: reference
status: active | outdated
category: networking | linux | windows | hardware | cooking | health
tags: [reference, category/subcategory]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Process Notes

Standing instruction sets the AI follows on a trigger phrase. Full template: [process.md.example](process.md.example).

```yaml
---
type: process
status: active | draft | retired
trigger: "Exact phrase that starts it"
tags: [ai/process]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## Archived Notes

Add to any note moved to the archive, keeping its original fields.

```yaml
status: deprecated
date_archived: YYYY-MM-DD
superseded-by: "[[Replacement Note]]"   # optional
```

---

## Tips

- **Start minimal.** You don't need all these fields from day one. Add them as patterns emerge.
- **Be consistent within a type.** Once you decide server notes include `hostname` and `ip`, do it for all of them.
- **Use Dataview to enforce standards.** A query for notes missing the `type` field is your hygiene check.
- **The Linter plugin** can auto-update the `updated` field on save, so you don't have to do it manually. Edits made by the AI through MCP don't go through Linter, so the session protocol should still have it bump `updated` on substantive edits.
- **`updated` is not proof of accuracy.** A recent date means someone touched the note, not that its facts were checked against live state.
