---
name: ideaforge-prune
description: Delete chosen old jots from the IdeaForge inbox and archive.
disable-model-invocation: true
---

# IdeaForge Prune

Delete only the old Jots the user picks. For formats and the active store, load the `ideaforge-storage` skill.

## 1. List

Find the active store. The threshold is the number of days in the invocation; the default is 30.

List the Jots older than the threshold, numbered and oldest first, each as its filename and first line, in two groups:

- **Inbox:** aged by `created`.
- **Archive:** aged by `absorbed`.

With none to list, say so and stop.

## 2. Pick

Ask which to delete: numbers, ranges, a whole group, or none. Delete exactly the picked Jots.

## 3. Unlink

For each archived Jot deleted, open the Topic named in its `absorbed-into` field and replace the Session log link to that Jot with its link text as plain text. A missing Topic needs no change.

## 4. Report

Give how many Jots were deleted from each group and which Topics were edited.
