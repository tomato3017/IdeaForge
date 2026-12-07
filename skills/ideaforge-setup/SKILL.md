---
name: ideaforge-setup
description: Configure an IdeaForge store at user or project scope.
disable-model-invocation: true
---

# IdeaForge Setup

Configure one Store. For store layout and config precedence, load the `ideaforge-storage` skill.

## 1. Scope

Use the scope given in the invocation; otherwise ask: **project** or **user**. The working directory never decides it.

- **Project:** config at `<project root>/docs/agents/ideaforge-config.md`. Pointer file: the project's `CLAUDE.md` if present, otherwise `AGENTS.md`; if neither exists, ask which to create.
- **User:** config `ideaforge-config.md` in this harness's user directory (`~/.claude/` for Claude Code). Pointer file: this harness's user-level instructions (`~/.claude/CLAUDE.md` for Claude Code). For another harness, take both from its documentation, and ask if they can't be established. Configure only the harness you are running in.

Done when the config path and pointer file are known.

## 2. Store path

Use the path given in the invocation; otherwise ask for the store root. Show it resolved to an absolute path.

- **User:** save the absolute path.
- **Project:** keep a relative path relative, resolved from the config file's directory, so the store travels with the repo.

## 3. Inspect

Read any existing config and the pointer file. Report:

- existing values this will replace;
- a non-folder in the way of the store root, `inbox/`, `topics/` or `archive/`;
- for user scope inside a project that has a project config: that the project config still wins in that project.

A broken or ambiguous existing config: report it and ask how to proceed.

## 4. Confirm

Show the scope, config path, absolute store root and pointer file, and get one confirmation.

## 5. Write

Write the config:

```markdown
# IdeaForge configuration

Store root: `<path>`

`inbox/` holds Jots, `topics/` holds Topics, `archive/` holds absorbed Jots.
Relative paths resolve from this file's directory.
A project configuration replaces the user configuration entirely.
```

Create the store root with `inbox/`, `topics/` and `archive/`.

Add or update an `## IdeaForge` section in the pointer file, leaving the rest of the file as it was:

- **Project:**
  ```markdown
  ## IdeaForge

  IdeaForge config: `docs/agents/ideaforge-config.md` (relative to this file). It replaces any user-level IdeaForge config.
  ```
- **User:**
  ```markdown
  ## IdeaForge

  IdeaForge config: `<absolute config path>`. If the current project has `docs/agents/ideaforge-config.md`, use that instead; it replaces this config entirely.
  ```

If a write fails, report which parts succeeded and which did not.

## 6. Verify and report

Read the pointer back, and check that it leads to the config and that the config's store root leads to the three folders. Report the scope, config path, store root and pointer file.

If another IdeaForge skill sent you here because no config existed, return to it now.
