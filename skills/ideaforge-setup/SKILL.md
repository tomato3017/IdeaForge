---
name: ideaforge-setup
description: Configure IdeaForge Markdown storage and persistent configuration discovery.
disable-model-invocation: true
---

# IdeaForge Setup

Configure storage; this operation does not capture or enrich ideas.

## 1. Establish scope and discovery

Ask for **project** or **user** scope unless the invocation specifies it. The current working directory does not authorize project scope.

- **Project:** establish the project root, then use `docs/agents/ideaforge-config.md` under it. Follow the host's existing persistent project-instruction convention. For the `CLAUDE.md` / `AGENTS.md` pattern, use `CLAUDE.md` if present, otherwise `AGENTS.md`; if neither exists, ask which to create.
- **User:** consult the current harness's documentation for its user directory and supported persistent user-instruction or discovery mechanism. Store `ideaforge-config.md` in that directory. Ask when either location or mechanism cannot be established; never guess.

Read any existing configuration and relevant persistent instructions before proposing changes. Configuration-repair workflows are outside this skill: report a broken or ambiguous configuration and ask how to proceed instead of silently replacing it.

Project configuration replaces user configuration entirely; use user configuration only when no project configuration exists. If configuring user scope while a project configuration exists, explain that the project configuration will still take precedence here.

Continue when the scope, configuration path, and supported discovery target are known.

## 2. Choose and inspect storage

Ask for one Markdown storage root unless supplied. Storage may be outside the project regardless of configuration scope.

Resolve a relative path from the directory containing `ideaforge-config.md`, **not** the session's working directory. Show the resolved absolute destination to avoid ambiguity.

The layout is:

```text
<storage-root>/
  inbox/    # Completed raw captures awaiting adoption
  ideas/    # Idea Markdown files
  topics/   # Topic Markdown files
```

Perform read-only checks: inspect existing directories and their accessibility, and identify missing directories or paths occupied by non-directories. For a missing root, inspect the nearest existing ancestor. Report blockers before proceeding. Do not create probe files, directories, or records to test access. Write access remains unverified until a real save succeeds.

Continue when the destination is unambiguous and the read-only findings have been reported.

## 3. Confirm and persist

Summarize the selected scope, configuration path, resolved storage root, discovery target, and any existing setup values being replaced. Obtain confirmation of scope and destination before writing. An explicit confirmation already supplied for these exact choices suffices; no second exact-text preview is required.

Write `ideaforge-config.md` using this structure, substituting the selected path:

```markdown
# IdeaForge configuration

Storage root: `/absolute/path/to/storage`

Use `inbox/` for completed raw captures, `ideas/` for idea Markdown files,
and `topics/` for topic Markdown files beneath this root.
Relative storage paths resolve from this configuration file's directory.
Project configuration replaces user configuration entirely; use user
configuration only when no project configuration exists.
```

Prefer storing the resolved absolute path. Create only parent directories needed for the configuration or discovery instructions; leave storage-directory creation to the first authorized save.

Add or update a concise pointer in the established persistent discovery target, preserving unrelated instructions. The pointer must tell future IdeaForge invocations where to read the configuration and state project-over-user precedence. For project scope, use a path relative to the persistent discovery file when the configuration is inside the same project, and state that anchor explicitly—for example, `docs/agents/ideaforge-config.md`, relative to this `CLAUDE.md`. Use an absolute path only when the configuration is outside the project. For user scope, use a path anchored to the harness's established user directory or an absolute path. A user-scope pointer must direct the agent to check the established project's `docs/agents/ideaforge-config.md` first and use the user file only when it is absent.

If either write fails, report which parts succeeded and what remains incomplete. Do not claim persistent discovery is configured until both the configuration and its supported discovery mechanism are in place.

## 4. Verify and hand back

Read back the configuration and discovery instructions. Verify that the pointer resolves to the intended file and that its storage root resolves to the confirmed destination.

Report the scope, configuration path, storage root, and discovery location. State that storage checks were read-only and storage write access is unverified; writing configuration is not a storage-save test.

If setup interrupted `/ideaforge-new`, resume it with the supplied thought preserved in the conversation. Setup alone has not durably captured that thought: claim capture only after its idea write succeeds.
