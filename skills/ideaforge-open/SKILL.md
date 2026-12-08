---
name: ideaforge-open
description: Resume or create an IdeaForge topic and start a session on it.
disable-model-invocation: true
---

# IdeaForge Open

Start a Session on one Topic. For formats and the active store, load the `ideaforge-storage` skill.

## 1. Pick the Topic

Find the active store.

- **No argument:** list the 10 most recently `updated` Topics by title (marking a Subtopic with its parent's title), and ask which to open or whether to start a new one.
- **Argument:** match it against Topic titles and filenames in `topics/`, by meaning as well as spelling. With one match, open it. With several, ask which. With none, offer a new Topic with that title.

A new Topic exists only in this Session until `/ideaforge-wrap-up` writes it.

## 2. Load and recap

Read the whole Topic file. Lead with its Summary, or briefly describe the Topic from the file if it has no Summary yet. Then recap where the user left off: the latest Session log entry, the last few Decisions, and every Open thread. For a new Topic, say it is new.

For a Subtopic, also read its parent: say what it is part of, and list the parent's Decisions relevant to this Subtopic. Go up one level only.

Leave Details unread until the conversation reaches their subject; then read the linked file.

## 3. Offer related Jots

Read the Jots in `inbox/` and offer those related to this Topic, each as its filename and first line. Show the full text of each Jot the user accepts; those Jots are now part of the Session and will be archived at wrap-up. When none are related, move on without mentioning the inbox.

## 4. Hand over

Ask where the user wants to start, then follow their lead: talking, grilling, brainstorming, any skill they invoke. Design talk is not an exemption from research: before recommending tools, mods, versions, or platforms, look them up and cite what you checked, loading any matching domain skill. If an answer rests on training data alone, say so up front rather than after being asked. Keep the Session on this one Topic. When they are done, they run `/ideaforge-wrap-up`; nothing is saved before then.
