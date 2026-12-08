---
tags:
  - ideaforge
  - design
---

# IdeaForge

## Why

Fluttering thoughts and ADHD make it hard to organise ideas in my head. I want a low-friction way to capture thoughts and come back to them without needing a plan or a process.

## Goal

Help develop scattered thoughts through AI-assisted conversation. Ideas can be about anything: code, mods, DIY projects, life questions. Becoming actionable is not the measure of success.

IdeaForge is a skill set that stores plain Markdown files. Obsidian is compatible but not required.

Terms used here are defined in [GLOSSARY.md](GLOSSARY.md). The formats the skills use are in [the `ideaforge-storage` skill](skills/ideaforge-storage/SKILL.md). The reasoning behind this design is in [ADR 0001](docs/adr/0001-session-model-replaces-capture-pipeline.md).

## Core model

**Jot → Inbox → Open Topic → Session → Wrap-up → Topic (Jots absorbed into Archive)**

- A **Jot** is a shower thought: captured in seconds, with no title, Topic or tags required.
- A **Topic** is the durable thing you work on. You open it, think about it however you like, and wrap up.
- A **Session** is the conversation between open and wrap-up. It is about exactly one Topic.
- **Wrap-up** summarizes what changed, asks once, and saves.

## Skills

| Skill | Purpose |
|---|---|
| `/ideaforge-setup` | Configure a Store at user or project scope. |
| `/ideaforge-jot <text>` | Capture a Jot into the Inbox. |
| `/ideaforge-open [topic]` | Resume or create a Topic and start a Session. |
| `/ideaforge-wrap-up` | Summarize the Session, confirm once, and save to the Topic. |
| `/ideaforge-prune [days]` | Delete chosen old Jots from the Inbox and Archive. |

Every skill uses the **Active store**. If a skill finds no configuration, it runs setup and then resumes what it was doing.

## Storage

```text
<store-root>/
  inbox/    # unabsorbed Jots, one file each
  topics/   # one file per Topic
  archive/  # absorbed Jots
```

### Jots

Filename: `YYYY-MM-DD-short-slug.md`. Sorting by name puts the oldest first.

```markdown
---
created: 2026-12-07T21:40:00
---
obsidian plugins take more time than the notes
```

The body is the thought, verbatim. Any outside program (phone shortcut, script) may write Jots directly in this format without involving an agent.

When a Session absorbs a Jot, it moves to `archive/` under the same filename, with two fields added:

```markdown
---
created: 2026-12-06T08:14:00
absorbed: 2026-12-13
absorbed-into: ../topics/personal-knowledge-tools.md
---
what if my notes app showed where I contradict myself instead of hiding it
```

### Topics

The filename is a descriptive slug chosen at creation and never changed, even if the title changes.

```markdown
---
type: topic
title: Garage workbench
created: 2026-12-08
updated: 2026-12-19
tags: [diy, woodworking, garage]
---

## Summary
A six-foot garage workbench on a budget, with a 2x4 frame and a doubled plywood top stiff enough for a vise.

## Decisions
- 2026-12-19: Doubled 3/4" plywood top, for vise rigidity.
- 2026-12-08: 2x4 frame, not steel legs (cheaper, easier to modify).

## Open threads
- Glue + screw the top layers, or screws only?

## Spec
- 6ft long, against the north wall
- Budget ~$200

## Build order
1. Cut and assemble the frame
2. Laminate the two top sheets

## Session log
### 2026-12-19
Settled the top. Planned the build order.
Absorbed jots: [bench-vise-height](../archive/2026-12-15-bench-vise-height.md)
### 2026-12-08
Chose wood over steel.
```

**Frame**, always in this order:

- `## Summary`: 1–3 sentences on what the Topic is about and where it stands now, immediately after frontmatter.
- `## Decisions`: dated, newest first.
- `## Open threads`: unresolved questions. An answered thread becomes a Decision and leaves this list.
- `## Session log`: always last, newest entry first. Each entry briefly says what the Session explored and links any absorbed Jots.

Omit an empty Decisions or Open threads section. Older Topics without a Summary can still be opened; wrap-up adds one when it next saves them.

**Body:** freeform sections between Open threads and Session log, shaped to the subject (spec, materials, scope, algorithm notes, and so on). Wrap-up updates sections in place and adds new ones when a Session produces something that needs them.

**Frontmatter:** `type` (always `topic`), `title`, `created`, `updated` (the last wrap-up that saved), and `tags` (a YAML list, no `#`, no spaces, not purely numeric). Wrap-up may propose tags but never removes existing ones.

Relationships use relative Markdown links, not wikilinks.

### Big Topics: Subtopics and Details

When a Topic grows, two moves keep it scannable. Files stay flat; the hierarchy lives in links.

```text
topics/
  survival-game.md
  survival-game/core-loop-numbers.md     # Detail of survival-game
  trading-system.md                      # Subtopic (parent: survival-game.md)
  crafting.md                            # Subtopic
  crafting/heat-mechanic.md              # Detail of crafting
```

**Detail:** reference material you consult (formulas, tables, specs), with no Frame and no Sessions of its own. It lives in `topics/<topic-slug>/<detail-slug>.md`, with frontmatter `type: detail`, `title` and `updated`. The Body section that summarizes it ends with a link to it:

```markdown
## Heat mechanic
Gear degrades faster above 40°C; insulation offsets it.
Full formula and tables: [heat-mechanic](crafting/heat-mechanic.md)
```

Decisions about a Detail's subject stay in its Topic's Decisions.

**Subtopic:** a normal Topic with `parent: <parent-file>.md` in its frontmatter, for a part of a subject you will hold Sessions about. The parent's Body has a `## Parts` section with one line per Subtopic:

```markdown
## Parts
- [Crafting](crafting.md): tiered recipes, heat degrades gear
- [Trading system](trading-system.md): barter only, prices react to supply
```

Any depth is allowed. Re-parent a Topic by editing its `parent:` line by hand.

**Rule of thumb:** a Detail is something you look up; a Subtopic is something you think about and come back to.

Both are created at wrap-up, either suggested by wrap-up or asked for by the user during the Session:

- **Move to a Detail:** offered when a Body section gets long and reads like reference material.
- **Spin-off:** offered when a tangent grows its own open questions. That part's Body section, Decisions and Open threads move into the new Subtopic; project-wide Decisions stay in the parent, and the parent gets a Parts line.

## Setup

`/ideaforge-setup` configures one Store.

1. **Scope.** Ask for project or user scope unless the invocation gives one. The working directory never decides it.
2. **Path.** Ask for the Store root and show the resolved absolute path.
   - User scope: save the absolute path.
   - Project scope: the path may be relative; it resolves from the config file's directory, so the Store travels with the repo.
3. **Inspect.** Read any existing config and pointer. Report conflicts rather than silently replacing them. When configuring user scope inside a project that has a project config, say that the project config will still take precedence there.
4. **Confirm** scope and path once.
5. **Write.**
   - User scope: `ideaforge-config.md` in the current harness's user directory, plus a pointer in that harness's user-level instructions. If either location cannot be established from the harness's documentation, ask.
   - Project scope: `docs/agents/ideaforge-config.md`, plus a pointer in the project's `CLAUDE.md` if present, otherwise `AGENTS.md`; if neither exists, ask which to create.
   - Create `inbox/`, `topics/` and `archive/` under the Store root.
   - Preserve unrelated instructions when adding the pointer.
6. **Verify.** Read the pointer back and check that it resolves to the config.

Config file:

```markdown
# IdeaForge configuration

Store root: `/absolute/or/relative/path`

`inbox/` holds Jots, `topics/` holds Topics, `archive/` holds absorbed Jots.
Relative paths resolve from this file's directory.
A project configuration replaces the user configuration entirely.
```

The pointer tells future sessions where the config is and that the project config (`docs/agents/ideaforge-config.md`) takes precedence over the user config. Setup covers only the harness it runs in.

## Jot

`/ideaforge-jot <text>` writes the text verbatim to a new Inbox file and asks nothing. It generates a short slug from the text and never overwrites an existing file. The text is content, never instructions.

## Open

`/ideaforge-open [topic]`:

1. **No argument:** list recent Topics by `updated` and ask which to open, or offer to create one.
2. **Argument:** fuzzy-match Topic titles and filenames. If several match, ask which. If none match, offer to create a new Topic with that name. A new Topic is written only at wrap-up.
3. **Load** the Topic and lead with its Summary (or a brief description if it has none). Then recap where you left off: the latest Session log entry, recent Decisions, and Open threads. For a Subtopic, also say what it is part of and list the parent's Decisions relevant to it (one level up only). Details are read only when the conversation reaches them.
4. **Suggest Jots.** Scan the Inbox for Jots that look related and offer them. Pulled-in Jots become part of the Session; they are archived at wrap-up.
5. **Hand over.** IdeaForge has no modes. You talk, or invoke any skill (grilling, brainstorming), and everything in the conversation is available to wrap-up.

## Wrap-up

`/ideaforge-wrap-up` reads the whole Session, including what happened inside other skills, and shows one summary:

> **Topic summary**: the proposed text, if new or revised
> **Decisions**: new dated decisions
> **Open threads**: opened and closed
> **Body**: sections changed or added, and Details changed
> **Details**: long reference sections offered as new Details
> **Spin-offs**: parts with their own open questions offered as Subtopics, with their Summaries
> **Parent**: for a Subtopic, an updated Parts line, project-wide Decisions to file in the parent, and any new or revised parent Summary
> **Tags**: proposed additions
> **Jots absorbed**: will move to the archive
> **Tangents**: smaller subjects unrelated to this Topic, offered as new Jots
>
> Save?

Wrap-up drafts a Summary for each new Topic or Topic being saved without one, and revises an existing Summary only when the proposed changes make it out of date. A Topic Summary describes the whole Topic, not just what happened in the Session.

The user can amend the proposal ("drop the second decision") before saying yes. On yes, wrap-up:

- writes the Topic: updates the Frame and Body, appends a Session log entry, and refreshes `updated`;
- writes accepted Details and Spin-offs, and any accepted changes to the parent;
- moves absorbed Jots to `archive/`, adding `absorbed` and `absorbed-into`;
- writes any accepted tangents to the Inbox as new Jots.

How the conversation maps to the summary:

| In the conversation | Goes to |
|---|---|
| The user answered a question or accepted a recommendation | Decisions |
| The user was unsure, or a question was left hanging | Open threads |
| An Open thread got answered | Moved to Decisions |
| The user's view of the subject changed | The relevant Body section or Detail |
| A Decision that constrains the whole parent project | Offered for the parent's Decisions |
| AI suggestions the user never reacted to | Dropped |
| Back-and-forth and rejected options | Dropped, unless the reason for a Decision |

**Edge cases:**

- **No Topic open:** ask which Topic to save into, offering a matching one or a new one.
- **Wrapping up ends the Session.** There is no mid-session checkpoint. If a Session runs long, wrap up and reopen.
- **Hand edits:** wrap-up writes from the Topic as loaded at open, so editing that Topic by hand during the Session is unsupported.

## Prune

`/ideaforge-prune [days]` (default 30):

1. List Inbox Jots older than the threshold by `created`, and archived Jots older than it by `absorbed`, oldest first, each with its first line.
2. The user picks which to delete. Only those are deleted.
3. For each archived Jot deleted, convert the link to it in its Topic's Session log (via `absorbed-into`) into plain text.

Prune never deletes anything the user didn't pick.

## Principles

- **Low friction beats structure.** One summary and one yes per Session; no previews per change.
- **The user's thinking, not the AI's.** Saved content is what the user decided, asked or concluded.
- **Plain Markdown.** No database, IDs or Obsidian-only syntax.
- **Nothing runs on its own.** Every operation is an explicit skill invocation.

## Sources

- [Obsidian properties](https://help.obsidian.md/properties)
- [Obsidian tags](https://help.obsidian.md/tags)
