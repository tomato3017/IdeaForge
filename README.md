<p align="center">
  <img src="assets/ideaforge-logo.png" alt="IdeaForge logo" width="900">
</p>

# IdeaForge

IdeaForge is a set of Claude Code skills for thinking through scattered ideas without a plan or process. Jot a thought in seconds. Later, open a topic, talk it through however you like, and wrap up to save what you decided.

Everything is stored as plain Markdown, so it works in any editor and with Obsidian.

## How it works

```text
/ideaforge-jot   →  inbox/          shower thoughts, one file each
/ideaforge-open  →  load a topic,   pull in related jots
   ...talk, grill, brainstorm...
/ideaforge-wrap-up → save decisions, open threads and changes to the topic
```

| Skill | Purpose |
| --- | --- |
| `ideaforge-setup` | Configure storage at user or project scope. |
| `ideaforge-jot` | Capture a raw thought into the inbox. Asks nothing. |
| `ideaforge-open` | Resume or create a topic and start a session. |
| `ideaforge-wrap-up` | Summarize what changed, confirm once, and save. |
| `ideaforge-prune` | Delete chosen old jots from the inbox and archive. |

## Usage

### Set up

```text
/ideaforge-setup
```

Setup asks for project or user scope and a storage path, then creates the folders and adds a pointer to your instructions so later sessions can find the configuration. Inside a project with its own configuration, that project's storage is used instead of your user storage.

### Jot a thought

```text
/ideaforge-jot what if my notes app showed where I contradict myself
```

This writes `inbox/2026-12-07-notes-contradictions.md`. Scripts and phone shortcuts can drop files in the same format directly:

```markdown
---
created: 2026-12-07T08:14:00
---
what if my notes app showed where I contradict myself
```

### Work on a topic

```text
/ideaforge-open personal knowledge tools
```

IdeaForge resumes the topic (or offers to create it), recaps where you left off, and suggests related jots from the inbox. From there the session is yours: just talk, or use any skill such as a grilling or brainstorming skill.

### Wrap up

```text
/ideaforge-wrap-up
```

You get one short summary of new decisions, open threads, changed sections, tags and absorbed jots. Say yes and it's saved. Absorbed jots move to `archive/`, and tangents can be saved as new jots.

## Topic files

Every topic starts with a short summary of what it’s about and where it stands. Below that are decisions, open threads, a freeform body, and the session log. Wrap-up keeps the summary current and adds one to older topics the next time it saves them.

```markdown
---
type: topic
title: Garage workbench
created: 2026-12-08
updated: 2026-12-19
tags: [diy, woodworking]
---

## Summary
A six-foot garage workbench on a budget, with a 2x4 frame and a doubled plywood top stiff enough for a vise.

## Decisions
- 2026-12-19: Doubled 3/4" plywood top, for vise rigidity.

## Open threads
- Glue + screw the top layers, or screws only?

## Spec                ← freeform body
...

## Session log
### 2026-12-19
Settled the top. Planned the build order.
```

Big projects can grow **Details** (reference files such as formulas or specs, stored in `topics/<topic>/`) and **Subtopics** (Topics with a `parent:` link, listed in the parent's `## Parts` section). Wrap-up offers both when a Topic gets large.

## Storage

```text
store-root/
├── inbox/    # jots waiting to be absorbed
├── topics/   # one file per topic
└── archive/  # absorbed jots
```

## Try it locally

From the parent directory of this repository:

```bash
claude --plugin-dir ./ideaforge
```

Or install it from a local marketplace inside Claude Code:

```text
/plugin marketplace add /absolute/path/to/ideaforge
/plugin install ideaforge@ideaforge
/reload-plugins
```

## Project status

Early development. The design is in [Design.md](Design.md).

## Repository structure

```text
.claude-plugin/   # Claude Code plugin and marketplace manifests
skills/           # Executable Claude Code skills
docs/adr/         # Architecture decision records
Design.md         # Product model and skill specification
GLOSSARY.md       # Domain language
```
