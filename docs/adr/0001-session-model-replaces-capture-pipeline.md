# Sessions on Topics replace the capture pipeline

IdeaForge originally modeled thinking as Capture → Ideas ↔ Topics. Every thought became an Idea file with a verbatim Original capture, and separate commands (new, enrich, split, promote, review) each required their own preview and approval. In practice the structure took more time than the thinking. We replaced it with Sessions: open one Topic, work through it in any way (talk, grill, brainstorm), and wrap up. Wrap-up saves what changed after one summary and one yes.

## Considered Options

- **Keep Ideas as a second record kind.** Rejected. A raw thought is captured as a Jot instead: a disposable inbox file that a Session absorbs into a Topic and then archives. Only Topics are durable.
- **Fixed sections vs freeform Topics.** Topics range from code and mods to DIY projects, so neither fits. We chose a hybrid: a fixed Frame (Decisions, Open threads, Session log) for fast resuming, and a freeform Body shaped to the subject.
- **Keep unendorsed AI ideas.** Rejected. Only what the user reacted to is saved, so a Topic contains only the user's own thinking.
- **Global store only.** Rejected. Stores can be configured at user or project scope. A project Store replaces the user Store entirely inside that project, and Stores never mix.

## Consequences

- Verbatim preservation now applies only to Jots, and only until they are pruned. A Topic records conclusions, not the conversation that produced them.
- Wrap-up only sees what remains in the conversation context, so very long Sessions may lose early detail to compaction. We chose not to add a mid-session checkpoint; the remedy is to wrap up and reopen.
- Wrap-up writes from the Topic as loaded at open. Editing the Topic by hand during a Session is unsupported.
- There is no migration from the old Idea format.
