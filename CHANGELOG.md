# Changelog

## 1.3.0

- Show verified todos in a card when the connected server offers `show_task_list` and the client supports MCP Apps.
- Use the returned todo link for the current account, including team spaces and directly shared lists.
- Keep analysis and unresolved changes in the reply. Use text when cards are unavailable or the user requests it.
- Refresh the connected tool list separately from updating the Codex or Claude Code skill.

## 1.2.5

- Use `set_tasks_status` for root todo status (backlog, in progress or done). It replaces `set_tasks_done`. Refresh cached MCP tool definitions when upgrading.
- Keep documents at the root. Read the parent to obtain each child's `subTaskRef` and use ordered `$push`, `$set` and `$pull` operations in `update_tasks` for subtasks.
- Document team member lookup, assignments and advisory relations between todos in the same space.
- Link to verified todos and lists, and use Markdown and Mermaid in descriptions. Both client packages include the updated planning skill.

## 1.2.0

- Add independent task kinds: default `todo_item` and reference-only `document`, kind-aware AI reads and progress tracking, and Markdown description guidance. Existing tools and IDs are retained. Updating this package does not update installed skills or refresh MCP tool definitions.

- Add guidance for complete list inventories with `list_tasks({ taskGroupId, page: 0 })`, following `nextPage` until null. Existing `open` and `recents` presets remain available.
- Pages contain up to 50 active root todos, including completed ones, with `totalCount`, dates, importance, and direct-child counts. Titles may be shortened to 128 Unicode codepoints with `…`; read full titles, descriptions, and children with `read_content`.
- Distinguish refreshing MCP tool definitions from updating installed plugin skills. A source version bump does not refresh every host cache or establish deployment/publication.
- Publish both client packages as 1.2.0. MCP implementation version, protocol negotiation and server deployment tags remain independent.

## 1.1.0

- Define THRW commands as delegated contextual planning and supported create, update, move, complete, reopen, or delete operations, rather than new-todo capture alone.
- Recognize case-insensitive English command forms and contextual phonetic spellings across the five supported languages, including native-script and voice-transcribed variants.
- Act on clear planning intent without a redundant save request while preserving no-save instructions, existing content, duplicate prevention, and host approval boundaries.
- Reuse existing planning structure before creating containers, preserve context across todos/descriptions/children, and audit each affected todo's saved description, schedule start/end, deadline, importance, and placement.
- Consolidate repeated instructions while retaining field audits, stage criteria, parent-completion gates, and write boundaries.

## 1.0.2

- Review parent completion after verification and on resumption; complete fully verified todos without an extra status request, while preserving pending work and explicit instructions to leave them open.
- Retain square prefixes when creating progress-stage subtasks whenever possible to improve readability and stage recognition.

## 1.0.1

- Explicitly recommend a fresh session or desktop app restart after installation and updates, while preserving active work and respecting supported reloads.
- Ask users to verify THRW tool and skill availability after reopening; keep unperformed checks pending.

## 1.0.0

- Restart the GitHub distribution with a common package version for Codex and Claude Code.
- Bundle one shared THRW planning skill, including three-stage work-progress tracking and clear automatic todo matching.
- Keep distribution and submission copy entirely in English, including the three progress-stage titles.
- Provide separate marketplace catalogs and client-specific MCP configurations.
- Document user-scoped chat-assisted installation, authentication, duplicate prevention, updates, and removal.

Package versions are separate from MCP server versions. A version in source does not establish publication, authentication success, or runtime verification. Earlier submission trial archives are not part of this distribution.
