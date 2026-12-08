---
name: ideaforge-wrap-up
description: Summarize the IdeaForge session, confirm once, and save it to the topic.
disable-model-invocation: true
---

# IdeaForge Wrap-up

End the Session: harvest what changed, show one summary, save on one yes. For formats and the active store, load the `ideaforge-storage` skill.

## 1. Identify the Session

The Topic is the one `/ideaforge-open` loaded in this conversation, along with the Jots pulled in there.

With no Topic open, find the active store, propose a matching existing Topic or a new one with a title, and ask. For an existing Topic, read it now.

## 2. Harvest

Read the whole conversation since the Topic was opened, including everything that happened inside other skills (grilling rounds, brainstorms). Sort it:

| In the conversation | Goes to |
|---|---|
| The user answered a question or accepted a recommendation | Decisions, dated today |
| The user was unsure, or a question was left hanging | Open threads |
| An existing Open thread got answered | Moved to Decisions |
| The user's view of the subject changed or grew | The relevant Body section or Detail, new or updated |
| A Body section grown long with reference material (formulas, tables, specs) | Details: offer to move it to a Detail |
| A part of this Topic that grew its own open questions | Spin-offs: offer it as a Subtopic |
| In a Subtopic, a Decision that constrains the whole parent | Parent: offer to file it in the parent's Decisions |
| In a Subtopic, a change the parent's Parts line no longer reflects | Parent: offer an updated Parts line |
| A smaller subject unrelated to this Topic | Tangents, offered as new Jots |
| AI suggestions the user never reacted to | Dropped |
| Rejected options and back-and-forth | Dropped, except as the reason for a Decision |

Done when every answer the user gave is either a Decision or deliberately dropped, and every Open thread is either still open or closed.

The user may have asked for a Detail or Spin-off during the Session; include those too. Also propose a few tags, reusing those other Topics already use.

For every Topic this wrap-up would write (including new Subtopics and any updated parent), draft a Summary if missing. Revise an existing Summary only if it no longer reflects the proposed saved state. Base it on what the user decided or endorsed, not on the Session chronology or unaccepted suggestions.

## 3. Confirm changes

Show one short preview of the changes, omitting unchanged items:

```markdown
**Saving to <Topic title>:**
- **Topic summary:** <new or revised text>
- **Decisions:** …
- **Open threads:** new …; closed …
- **Body:** <section or Detail>: what changes
- **Details:** move <section> to <file>?
- **Spin-offs:** <part> as a Subtopic? Summary: …
- **Parent:** Parts line: …; file in parent: <decision>; Summary: <new or revised text>
- **Tags:** + …
- **Jots absorbed:** <filenames>
- **Tangents to jot:** …

Save?
```

If the user amends it, revise the proposal and any affected Topic Summaries, then ask again. On yes, save. On no, write nothing. If nothing changed, say so and stop without writing.

## 4. Save

- **Topic:** write it from the version loaded at open, or create it with a slug filename for a new Topic. Apply the approved changes in Frame order: put `## Summary` first after frontmatter, add new Decisions at the top of their section, update Open threads and the Body, add a Session log entry at the top of the log, set `updated` to today, and add the tags. Keep existing tags.
- **Details:** write each accepted Detail to `topics/<topic-slug>/`, and leave a short summary plus link in its Body section. Update any existing Detail the Session changed.
- **Spin-offs:** create the Subtopic with `parent:` set and its own Summary, move that part's Body section, Decisions and Open threads into it, give it a first Session log entry, and add its line to this Topic's `## Parts`. Project-wide Decisions stay here.
- **Parent:** apply the accepted Parts line, Decisions and any Summary change to the parent, and set its `updated` to today.
- **Absorbed Jots:** move each one to `archive/` under the same filename, adding `absorbed` (today) and `absorbed-into` (the relative link to the Topic).
- **Tangents:** write each accepted tangent as a new Jot in `inbox/`.

## 5. Report

Give the Topic path and one line for each file changed. The Session is over.
