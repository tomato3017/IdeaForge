<p align="center">
  <img src="assets/ideaforge-logo.png" alt="IdeaForge logo" width="900">
</p>

# IdeaForge

IdeaForge is a set of AI-assisted workflows for capturing and developing scattered thoughts without requiring a plan, category, or outcome first.

It stores ideas as ordinary Markdown files, so the result remains portable, readable, and compatible with tools such as Obsidian. The core model is:

**Capture → Ideas ↔ Topics**

This is not a required pipeline. An idea can remain a short, standalone thought or evolve through repeated exploration.

## What it does

IdeaForge currently ships three Claude Code skills:

| Skill | Purpose |
| --- | --- |
| `ideaforge-setup` | Configure persistent Markdown storage and make the configuration discoverable in later sessions. |
| `ideaforge-new` | Capture text verbatim or adopt completed files from an inbox. |
| `ideaforge-enrich` | Explore an existing idea or topic, preview proposed changes, and save only after approval. |

The broader model—including splitting ideas, discovering topics, promoting ideas into topics, and reviewing the collection—is documented in [Design.md](Design.md) but is not yet included as executable skills.

## Principles

- **Capture first, organize later.** Thoughts do not need to be polished, atomic, or actionable.
- **Preserve the original.** The initial capture stays verbatim in its own section while later understanding evolves separately.
- **Keep the user in control.** Capture can happen immediately, but synthesized text and enrichment changes require a preview and approval before they are saved.
- **Distinguish viewpoints.** AI suggestions, uncertainty, and the user's confirmed views are kept separate.
- **Use portable files.** Records are Markdown with YAML frontmatter and relative Markdown links—no database or Obsidian-specific syntax is required.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/plugins) with plugin support
- A directory where IdeaForge can store Markdown files

## Try it locally

From the parent directory of this repository, start Claude Code with the plugin loaded:

```bash
claude --plugin-dir ./ideaforge
```

Then configure IdeaForge:

```text
/ideaforge:ideaforge-setup
```

Setup asks whether configuration should apply to the current project or to your user environment, then asks where to store your Markdown collection. It performs read-only checks before writing the configuration.

To add this repository as a local marketplace and install the plugin persistently, run these commands inside Claude Code:

```text
/plugin marketplace add /absolute/path/to/ideaforge
/plugin install ideaforge@ideaforge
/reload-plugins
```

The repository can also be added from GitHub with `owner/repository` in place of the local path once it is published.

## Usage

### Capture a thought

Pass the text you want to preserve to the capture skill:

```text
/ideaforge:ideaforge-new What if personal notes showed contradictions instead of smoothing them away?
```

IdeaForge creates a new file without adding analysis, tags, status, or a topic assignment. A new record starts like this:

```markdown
---
type: idea
title: "Show contradictions in personal notes"
created: "2026-01-01T12:00:00Z"
updated: "2026-01-01T12:00:00Z"
tags: []
---

## Original capture

What if personal notes showed contradictions instead of smoothing them away?
```

You can also adopt one or more completed files from the configured `inbox/` directory by supplying their explicit paths. IdeaForge never scans the inbox for unspecified files.

### Develop an idea

Invoke enrichment with an existing idea or topic:

```text
/ideaforge:ideaforge-enrich ideas/show-contradictions-in-personal-notes.md
```

IdeaForge explores the thought conversationally. When there is something worth retaining, it presents a concise save preview. The file is changed only after you approve that preview.

For ideas, saved development lives between the metadata and the untouched original capture:

```markdown
## Developed understanding

### Current understanding

...

### Open questions

...

### Unclear areas

...

## Original capture

...
```

Empty subsections are omitted. Enrichment also refreshes the `updated` timestamp and may add relevant tags while preserving existing tags.

## Storage

IdeaForge uses one configured storage root:

```text
storage-root/
├── inbox/    # Completed raw captures awaiting adoption
├── ideas/    # Individual ideas and their developed understanding
└── topics/   # Durable syntheses spanning related ideas
```

Every record has YAML frontmatter containing its type, title, creation time, update time, and tags. Filenames are descriptive and remain stable even if a title later changes. Relationships use relative Markdown links.

Storage can live inside or outside a project. Project configuration takes precedence over user configuration rather than merging with it.

## Project status

IdeaForge is in early development. The current plugin implements setup, capture, inbox adoption, and enrichment. See [Design.md](Design.md) for the complete product model and planned workflows.

## Repository structure

```text
.claude-plugin/             # Claude Code plugin and marketplace manifests
docs/agents/                # Project-scoped IdeaForge configuration
skills/                     # Executable Claude Code skills
Design.md                   # Product model and workflow specification
```
