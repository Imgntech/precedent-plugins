# Precedent plugins

Version 4.13.0. Connects to https://precedent.biz/mcp. Contains skills and remote MCP configuration only. No Python, npm package, local server, credentials, or application source.

## Install

Add https://github.com/Imgntech/precedent-plugins as a marketplace in your assistant's plugin settings, then install Precedent. In Claude use Customize → Plugins → Personal → Add marketplace. In Codex use the plugin marketplace controls.

CLI equivalents:

```sh
codex plugin marketplace add Imgntech/precedent-plugins
codex plugin add precedent@precedent
```

Inside Claude Code:

```text
/plugin marketplace add Imgntech/precedent-plugins
/plugin install precedent@precedent
```

With Antigravity CLI:

```sh
agy plugin install https://github.com/Imgntech/precedent-plugins/tree/main/plugins/precedent
```

Authorise the plugin's MCP connection in your assistant, choose your workspace, and start a fresh conversation. Ask: “Set up Precedent for this project and load the decisions that apply.” In a git repository that is already recorded, the assistant asks nothing more. If you are the only person in the workspace and it has at most one Area, it adds the repository and records its decisions in that Area, or in a new one named after the repository, once you accept. Otherwise it asks which Areas the repository follows and where its decisions are recorded, and saves a credential-free .precedent.json where project files are available. Without files, choices last for the conversation. Project setup requires a deployment exposing setup_project and get_area_context, and adding a repository also needs add_repository. If setup_project or get_area_context is unavailable, the skill reports that the server needs an update instead of claiming the project is set up.

## Upgrading from 1.x

This release requires a server exposing setup_project, get_area_context, list_areas and list_types. Update the server first. Refresh the marketplace and plugin, then start a fresh conversation so the assistant reloads its tools and skills.

A version 1 .precedent.json is refused. Ask the assistant to run setup_project again, confirm the recording Area and up to three checking Areas, and save the returned version 2 file. It uses recordAreaId, checkAreaIds and paths[].areaId. Preserve the old file until the replacement is validated; do not just change its version number. setup_project returns the base project choices, not optional path mappings. If the old file has paths, keep each intended glob, validate its former nodeId as an Area ID with get_area_context, and restore the mapping as { glob, areaId } in the new file. Check that the intended changed-file paths still select the same Areas before replacing the old file. Project choices do not grant access, and existing connection permissions still apply.

Update any project-specific instructions or scripts using the old MCP tool and field names. If the project uses the decision-check GitHub Action, pin Imgntech/check-decisions@v2, which reads version 1 and version 2 project files, before or together with its new project file. The plugin update does not update that Action or its GitHub Secret.

This release also lets your assistant approve, revise, reaffirm, supersede, reverse or archive a decision, or change its owner, when you ask. Each of these changes needs an accepted prompt in your assistant's app. An app that cannot show the prompt is refused and given a link to make the change in the web app. When the app can show it, the same prompt also comes before each draft and other write. An app set to answer prompts by itself accepts them for you, so untick Decide when you connect an assistant that runs unattended. Changing a decision needs the Decide permission, and a connection approved before Decide existed does not have it. Reconnect: remove Precedent in the assistant, connect again, and leave Decide ticked on the approval screen. A workspace administrator can turn this off with Assistants can decide under Settings → Approvals. On a decided decision, revising, reaffirming, superseding, reversing and archiving wait for its Areas' approvals unless yours completes them; changing the owner applies at once.

## Upgrading from 2.x

Release the application first. Until you refresh, confirm_decision is gone; approve_decision, ask_for_approval and request_changes replace it.

## Optional reminders

Ask to use the enable-reminders skill in a trusted local project. It explains prompt sharing, checks native MCP hook support, and configures only an explicitly requested project reminder or session brief hook. No hooks run just because you installed the plugin. Chat-only assistants use the decision-librarian skill without local hooks.

## Updates and removal

Use your assistant's plugin manager to refresh this marketplace and update or uninstall Precedent. Start a fresh session afterwards. Remove any project reminder before uninstalling; it lives in project settings. Uninstalling does not revoke your connection: revoke unused connections in Precedent Settings → Assistants. Keep .precedent.json if you plan to reconnect.

## Moving from a script or manual setup

Use one Precedent connection and one copy of the skill per assistant. Uninstall the old managed setup with its original client, scope and node options, or remove the manual connection and standalone skill in your assistant. Remove old Precedent hooks while preserving unrelated entries, then install this plugin and authorise it. Do not delete .precedent.json. Revoke old connections only after checking that no other installation uses them.

Self-hosted users should use their deployment's MCP URL and skill download instead of this package. Full instructions: https://precedent.biz/docs/agents

## Release contents

Generated from the canonical skills and integration manifests maintained by Precedent. Releases include no executable hooks. File changes and version history are available through this repository's Git history.
