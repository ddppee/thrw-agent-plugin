# Other MCP clients

Use the client's own MCP registration UI or configuration format:

- Name: `thrw`
- URL: `https://api.thrw.cc/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth discovery and Dynamic Client Registration
- Recommended complete scopes: `openid email thrw:read thrw:write`

The client must support this transport and authentication flow. No API key, client secret, or access token is supplied in this repository. Let the client store credentials through its supported secure mechanism, not in public configuration or chat.

`thrw:read` enables reads. `thrw:write` enables reads and writes under the service's scope policy. `openid` and `email` are identity permissions; `email` requires `openid`. Configure the grant supported by the client and chosen by the user. Do not claim a client supports scope selection unless verified in that client.

## Todo cards

When available, `show_task_list` takes 1–50 distinct root todo IDs from previous results. It shows the first ten rows by list. Show more expands the remaining rows locally. Refresh checks the todos already on the card. Ask again to find new matches.

A checkbox uses `set_tasks_status` for one todo, subject to the usual permissions and client approval. Reopening returns it to the backlog. If a change is unconfirmed, refresh before trying again. A client that cannot display the card can still provide a text response.

## Client configuration

The JSON formats in `plugins/codex/mcp.json` and `plugins/claude-code/.mcp.json` are client-specific examples. Do not paste one into an unrelated client's configuration without adapting it to that client's documented format.

## Complete list inventories

Use page mode in `list_tasks` for a complete inventory.

1. Use `list_task_group_hierarchy` to obtain the desired `taskGroupId`.
2. Call `list_tasks({ taskGroupId: "<returned-list-id>", page: 0 })` without `preset`.
3. Read `tasks` and call the same list with the returned `nextPage` until it is null. For all lists, repeat for each list ID.

Each page returns `taskGroupId`, `page`, `pageSize: 50`, `totalCount`, `nextPage`, and up to 50 non-deleted root todos, including completed ones, in list order. `totalCount` counts roots only; empty and out-of-range pages return an empty array and `nextPage: null`. Unavailable lists return errors rather than masquerading as empty lists. Concurrent changes are not frozen across calls.

Each item includes `id`, `title`, `kind`, `parentTaskId: null`, `isStarred`, and `subTaskCount`; only `todo_item` includes `status`. Documents omit inactive completion fields. Optional `scheduledStartLocal`, `scheduledEndLocal`, and `dueLocal` retain the user's time zone. `completedSubTaskCount` is omitted when zero. `subTaskCount` covers all visible active direct children, which are todos; `completedSubTaskCount` counts completed children. Children do not occupy page slots. Titles over 128 Unicode codepoints become the first 127 plus `…`. Use `read_content` with `entity: "task"` and the returned `id` for the full title, description, and children.

Existing `list_tasks({ preset: "open" })` and `list_tasks({ preset: "recents" })` calls retain their existing bounds. Open selects backlog and in-progress todo roots; recents includes both kinds. Do not combine `preset` with page arguments. A client holding older schemas may keep using presets but reject or fail to understand page calls. Refresh `tools/list` through the host's supported refresh/reconnect flow; a new conversation or restart may be needed. A version bump alone does not invalidate every cache. Do not delete credentials or repeat OAuth by default. Updating a plugin package or standalone skill is a separate client action; refreshing MCP metadata does not replace installed skills. This source does not assert deployment, publication, or runtime verification in every host.

## Skills are separate

An MCP connection exposes tools and context. It does not automatically install the planning skill. If the client supports Agent Skills, install the complete folder at `skills/thrw-plan-and-organize` according to that client's instructions. If it does not, report that only MCP was connected; do not label a tool description or pasted prompt as a persistent installed skill.

Use [INSTALL.md](../INSTALL.md) for duplicate prevention and separate MCP/skill verification. Each client controls its tool approvals and credential storage. This distribution does not guarantee per-call approval UI, implicit skill selection, or support for all clients.

## Task kinds

From MCP 1.2.5, use `set_tasks_status` in place of `set_tasks_done`. Refresh the connection after deployment if the client still lists the old tool.

Root items support `kind: "todo_item" | "document"`. Root todos use `status: "backlog" | "in_progress" | "done"`. Use `set_tasks_status` for root status. Read a parent to obtain its eight-character `subTaskRef` values. Send an ordered `subTasks` array inside that parent’s `update_tasks` item with one `$push: { title, status? }`, `$set: { subTaskRef, title?, status? }`, or `$pull: { subTaskRef }` per element. Subtasks support title and status.

Use `list_team_members({ spaceId })` to match team members by name. Set the root’s `assigneeUserId` and/or `assigneeText` in `create_tasks` or `update_tasks`. Omit both to keep an existing assignment, or pass both as null to clear it.

Use `add_task_relation` to link a predecessor, successor, or related todo within one space. Use `list_task_relations` to find its relation ID for `remove_task_relation`. These links never block edits or status changes.

Root kind and stored status are independent. A root kind-only update preserves the previous completion state, and switching back to todo exposes that state again. AI/MCP root task reads include kind; root documents omit `status` instead of returning null or false. General pages, recents and search include both root kinds; open work selects todos. This read projection is not a full sync row and must not be converted into a patch that clears or defaults missing status. Root description content supports Markdown for either kind.

Refresh MCP tool metadata through the host's supported flow. Update the installed plugin or standalone skill separately. Neither step requires resetting OAuth credentials.

## Writing todo descriptions

Use Markdown in the `description` field of `create_tasks` and `update_tasks` for any supported root item. Use headings, lists, and emphasis where helpful, especially for `kind: "document"`. Use Markdown tables for tabular data and fenced `mermaid` code blocks when a diagram clarifies a workflow or relationship.

```mermaid
flowchart LR
  Draft --> Review --> Publish
```

Refresh the connection if the client shows older guidance. Check `initialize` for `serverInfo.version` and `tools/list` for Mermaid guidance in both description fields.

## Todo and list links

Prefer the exact `url` returned by `show_task_list`. For list-only access use the supplied signed-in link. Never infer team membership from list access or generate a sharing link.

For verified team members include the space, as in `https://app.thrw.cc/?space=<spaceId>&task=<rootTaskId>` or `https://app.thrw.cc/?space=<spaceId>&list=<taskGroupId>`. Keep the space when appending a child reference.

Use these forms for personal items.

- Root todo: `[Todo name](https://app.thrw.cc/?task=<rootTaskId>)`.
- Child todo: `[Child name](https://app.thrw.cc/?task=<parentTaskId>&subTaskRef=<subTaskRef>)`; use only a known parent relationship.
- List: `[List name](https://app.thrw.cc/?list=<taskGroupId>)`; the default list can use `list=D`.

Replace placeholders with IDs observed in tool results, URL-encode values and escape Markdown labels. Keep a plain name if its ID or parent is unknown. Do not make taskGroupCollection links. A workspace task link resolves its current containing list; it wins over a conflicting list hint. Users sign in when needed; unavailable targets show a generic notice and open the default list. Refresh preserves an open detail, while closing it removes the task target without adding a detail-history entry. Calendar interaction is unchanged.
