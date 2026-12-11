---
name: enable-reminders
description: Enable, disable, or repair optional Precedent decision reminders and the session brief hook when the user explicitly asks. Requires a local project, a connected Precedent MCP server, and native mcp_tool hook support in Codex or Claude Code.
---

# Precedent project reminders

Only act when the user requests setup, repair, or removal of reminders or the session brief hook. Installing the plugin or linking a project does not enable either.

1. Explain that a reminder sends each submitted prompt to the connected Precedent deployment, checks the project's Areas and the refs the prompt names for warnings (expired or expiring exceptions, superseded decisions, overdue reviews), searches related decisions, and can wait up to three seconds. It does not capture transcripts or create drafts. Obtain agreement to prompt sharing if the user's request did not already include it. The session brief hook sends no prompt text. After a clear or a compaction, and at startup in Codex, it asks Precedent for the project's decisions in force.
2. Identify the current assistant and check its installed version's native `mcp_tool` hook support using its help or official hook reference. Do not invent a command-hook fallback. Without supported hooks or project files, explain that decision-librarian still works when invoked and stop setup.
3. Use decision-librarian to load and validate this project's `.precedent.json` as its rule 5 says. Resolve any deployment, workspace, or Area mismatch first, and set the project up again if the file is neither version 2 nor version 3. Never install a workspace-wide reminder as a fallback for invalid project settings.
4. Inspect configured MCP connections and use the exact name of the connected Precedent server. Plugin names can be scoped: Claude Code uses `plugin:<plugin-name>:<server-name>` (normally `plugin:precedent:precedent`). Codex names must be read from its active configuration or tools, not guessed from Claude's convention. Before editing hooks, check each hook the user asked for with the saved project. For a reminder, verify `get_agent_context` succeeds with a short sample query. For the session brief hook, call `get_project_brief` with `format: "hook"` and the `maxChars` of that assistant's entry in step 6a (8000 in Claude Code, 6000 in Codex); the check passes only when the returned `additionalContext` begins "Precedent project brief". Any other result, including "An Area in this .precedent.json is unavailable", means the project's Areas are resolved first, as step 3 says. If the server does not expose `get_project_brief`, explain that the deployment needs an update for the brief and write no SessionStart entry; a requested reminder whose check passes is still installed. When the user asked for both and `get_project_brief` passes but `get_agent_context` fails, install the brief hook, install no reminder, and say why. Do not add another server or OAuth grant.
5. Read `.claude/settings.json` for Claude Code or `.codex/hooks.json` for Codex in this project. Invalid existing JSON requires repair with the user; never overwrite it. Preserve all unrelated settings, matchers and hooks. Check project and user hooks for duplicate Precedent reminders. If an account reminder already runs, explain the overlap and resolve it before adding another. For the session brief hook, also look for a Precedent SessionStart hook in `.claude/settings.local.json`, `.codex/config.toml` and the user's own settings, including an older `~/.precedent/on-session-start.sh` command. If you find one, explain it and add nothing until the user has removed it or has explicitly asked you to change it. Do not edit account-wide hooks, a user-level file or `~/.precedent/on-session-start.sh` without an explicit request.
6. Skip this step, and step 1's agreement to share prompts, when the user asked only for the session brief hook. Merge exactly one `UserPromptSubmit` entry with this hook, substituting the actual server name and the entire validated project object, a version 2 or version 3 file:

```json
{
  "type": "mcp_tool",
  "server": "EXACT_CONNECTED_SERVER_NAME",
  "tool": "get_agent_context",
  "input": { "prompt": "${prompt}", "project": {} },
  "timeout": 3
}
```

The containing structure is `{"hooks":{"UserPromptSubmit":[{"hooks":[HOOK]}]}}`. Never write the placeholder name or empty project. Leave out `format`: the default hook format is the one assistants accept, and it puts warnings ahead of related decisions in `additionalContext`. Update an existing matching Precedent hook instead of appending a duplicate. Do not add Stop hooks, blocking hooks, tokens, scripts, or transcript capture. Add a SessionStart hook only as step 6a describes.

**6a.** If the user asked for the session brief hook, merge exactly one `SessionStart` entry with this hook, substituting the actual server name and the entire validated project object:

```json
{
  "matcher": "clear|compact",
  "hooks": [
    {
      "type": "mcp_tool",
      "server": "EXACT_CONNECTED_SERVER_NAME",
      "tool": "get_project_brief",
      "input": { "project": {}, "format": "hook", "maxChars": 8000 },
      "timeout": 10
    }
  ]
}
```

That entry is for Claude Code. In Codex use this one:

```json
{
  "matcher": "startup|clear|compact",
  "hooks": [
    {
      "type": "mcp_tool",
      "server": "EXACT_CONNECTED_SERVER_NAME",
      "tool": "get_project_brief",
      "input": { "project": {}, "format": "hook", "maxChars": 6000 },
      "timeout": 10
    }
  ]
}
```

The containing structure is `{"hooks":{"SessionStart":[ENTRY]}}`, in the same project file as the reminder: `.claude/settings.json` for Claude Code or `.codex/hooks.json` for Codex. `project` is the saved version 2 or version 3 `.precedent.json`. Never write the placeholder name or empty project. Add no other field to the entry. Do not add the `resume` matcher: a restored session already holds the brief. Before writing, tell the user that this file is shared through the repository, so the hook then runs for every teammate who trusts the folder and has Precedent connected. A SessionStart hook with `type: "mcp_tool"`, this connection's `server` and `tool: "get_project_brief"` is this skill's existing entry: update it instead of adding a second. One with `tool: "get_project_brief"` under a different Precedent server name is this skill's older entry: repair its `server` instead of adding a second. If that hook sits in an entry with another matcher and is the entry's only hook, set the entry's matcher to the matcher of this assistant's entry above (`clear|compact` in Claude Code, `startup|clear|compact` in Codex), including when the entry has no matcher. If the entry has other hooks, move the brief hook to an entry of its own with the matcher of this assistant's entry above and leave the others as they were. Leave every other SessionStart entry unchanged.
7. Show the resulting project file and connection name. Ask the user to review and trust the hook through their assistant and start a fresh session. Do not grant hook trust on their behalf or claim the hook ran until a submitted prompt has actually produced a hook result. Disconnected or timed-out hooks supply no context; they do not block work. Empty search results are valid and do not establish compliance. When a reminder carries a "Precedent warnings" section, surface each warning to the user as decision-librarian rule 4 requires. For the session brief hook, tell the user that it adds the brief again after a clear or a compaction. At launch Claude Code never runs this hook, and in Codex it can run before the server is ready, so decision-librarian rule 5 loads the brief before planning. When the brief carries a 'Precedent warnings' section, surface each warning as rule 4 requires. Do not claim the hook ran until a line beginning 'Precedent project brief' has appeared after `/clear` in Claude Code, or in a new session in Codex. Codex skips a new or changed hook until the user trusts it. Claude Code runs every hook in a folder the user has trusted, including one that has changed.

For removal, delete this connection's `get_agent_context` reminder and its `get_project_brief` SessionStart hook, or only the one the user names, and delete any entry that is left without hooks. Preserve unrelated entries and settings. Remove them before uninstalling the plugin. If project choices change, update the saved `project` object in each of them as part of relinking. If the plugin's connection name changes after an update, repair each of them using the newly observed name.
