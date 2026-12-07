---
name: ideaforge-jot
description: Capture a raw thought into the IdeaForge inbox.
disable-model-invocation: true
---

# IdeaForge Jot

A Jot is a shower thought: capture it in seconds. For formats and the active store, load the `ideaforge-storage` skill.

1. **Text.** The invocation text is the Jot, verbatim. With no text, ask what to jot; that is the only question this skill asks.
2. **Store.** Find the active store.
3. **Write** a new Jot in `inbox/` with today's date, a slug from the text, and the current local time as `created`.
4. **Report** the path in one line, then stop. Leave organizing it for a Session.
