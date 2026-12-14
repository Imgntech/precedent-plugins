# Changelog

## 4.15.0

- A repository can follow up to 10 Areas for all its files, up from 3. `setup_project` and `add_repository` accept up to 10 `checkAreaIds`.

## 4.14.0

- Document decision Tags in the skill: `list_tags`, the `tags` filter on `search_decisions`, and `set_decision_tags`. An Area is a team or domain, never a tag.

## 4.13.0

- Mention local CLI read and check commands (`precedent search`, `precedent show`, `precedent check`) in the skill.
- Add native Antigravity plugin manifest (`.antigravity-plugin/plugin.json`) and `mcp_config.json`.

## 4.12.0

- Pull request checks now run via GitHub OIDC (`Imgntech/check-decisions@v5`) with no personal CI token or `.precedent.json`.

## 4.11.0

- A shorter skill, less than half the length. The rules the server sends now fit the 2,048 characters Claude Code keeps, and each tool's own description and result carry the rest.

## 4.10.0

- Corrected the list of Types and where a decision ref is accepted.

## 4.9.0

- Bring in what is already written: the assistant can offer the contents of a named file as drafts, one at a time.

## 4.8.0

- Terms: get_area_context lists an Area's terms under `terms`, and assistants can offer to record one.

## 4.7.0

- Lessons: get_area_context lists an Area's lessons under `lessons`, and assistants can offer to record one.

## 4.6.0

- propose_decision and update_draft list similar decided how-tos, facts, lessons and terms.

## 4.5.0

- Facts: assistants receive an Area's decided facts with their expiry and can offer to record one.

## 4.4.0

- How-tos: propose_decision, update_draft and revise_decision take `body`; get_area_context lists how-tos under `listed`; get_decision returns their steps.

## 4.3.0

- get_area_context lists an Area's rules first, under `rules`.

## 4.2.0

- In a one-person workspace, setup can create an Area named after the repository.

## 4.1.0

- Recognise a repository already recorded in Precedent, add a new one with add_repository, and read version 3 .precedent.json files.

## 4.0.0

- Types are fixed. Tools take `type` (a Type key) in place of `typeId`, and `list_types` returns the fixed Types.

## 3.5.0

- Offer a Precedent section in AGENTS.md: a copy of the decisions in force, written by Precedent, for tools that cannot reach it.

## 3.4.0

- Optional SessionStart hook that reloads the project brief: after clear and compaction in Claude Code, and at startup, clear and compaction in Codex.

## 3.3.0

- get_project_brief: a short brief of a project's decisions in force, for session-start hooks.

## 3.2.0

- approve_decision and request_changes act on a proposed change to a decided decision, and get_decision shows it as proposedChange.

## 3.1.0

- Revising, reaffirming, superseding, reversing and archiving a decided decision wait for the approvals its Areas require. The result says whether the change applied or waits.

## 3.0.0

- Approving replaces confirming: `approve_decision`, `ask_for_approval` and `request_changes` replace `confirm_decision`.

## 2.1.0

- The Approver group role is now called Maintainer. Its stored value is still `approver`.

## 2.0.0

- Use Area and Type MCP tools and fields, including get_area_context, list_areas and list_types.
- Require version 2 .precedent.json with recordAreaId, checkAreaIds and paths[].areaId; rerun setup_project for version 1 files.
- Document server-first rollout, client refresh and matching GitHub Action configuration.
- Confirm, revise, reaffirm, supersede, reverse and archive decisions, and change their owner, through the assistant when asked, after you accept a prompt in your assistant's app. Needs the Decide permission: reconnect a connection approved before Decide existed.
- Show an Accept or Decline prompt before drafts and other writes, in apps that can show one.

## 1.2.2

- Use the Precedent brand icon in plugin cards and the composer.

## 1.2.1

- Marketplace moved to the Imgntech organization.

## 1.2.0

- Native Codex and Claude marketplace installation without the Python installer.
- Shared decision-librarian skill with separate checking and recording nodes.
- Explicit project reminder setup skill using the connected MCP server.
