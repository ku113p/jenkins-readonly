---
name: jenkins-readonly
description: Read Jenkins through the read-only Jenkins MCP server - why a build failed, which commit and parameters a build ran with, what is running or queued, how a job is configured, test reports and console logs. Use whenever the user asks about Jenkins jobs, builds, pipelines or deploy runs. Never use it, or anything else, to start, stop, rebuild, cancel, approve or reconfigure anything in Jenkins.
---

# Jenkins, read only

## The rule: read only, always

Read-only access is mandatory here, not a preference. A Jenkins API token usually carries all of its owner's rights. One
wrong call can deploy to production, abort someone's release, approve a pipeline input or run a Groovy script on the
controller, and that script can read every credential Jenkins stores. So:

- Use only the read tools listed below.
- Never start, rebuild, replay, stop or abort a build, cancel a queue item, answer a pipeline input, change a job or node
  configuration, or run a script. That holds for these tools and for every other path too: curl, wget or any HTTP client,
  the Jenkins CLI, a browser, a script you write, another MCP server.
- Never read, print, copy or use the Jenkins token yourself: not from environment variables, `.env` files, config files,
  the plugin settings or the system credential store. It is for the MCP server only.
- If the user asks for a write action ("run the build", "abort it", "approve the input"), do not do it. Give them the job,
  the parameters and the place to click, and let them do it in Jenkins themselves.
- If a read tool is missing, fails or is refused, report that. Do not look for a way around it.
- If you can see write tools (`build_item`, `stop_build`, `cancel_queue_item`, `submit_input`, `set_item_config`,
  `set_node_config`, `run_groovy_script`), the server is misconfigured. Do not call them; tell the user that the Jenkins
  MCP server must run with `--read-only`.

## Read tools

| Need | Tools |
|---|---|
| Find a job | `query_items`, `get_item`, `get_all_items` |
| A build | `get_build`, `get_build_console_output`, `get_build_parameters`, `get_build_test_report`, `get_build_scripts` |
| Artifacts | `get_all_build_artifacts`, `get_build_artifact`, `get_build_artifact_url` |
| Running and waiting | `get_running_builds`, `get_all_queue_items`, `get_queue_item`, `get_pending_inputs` |
| Job and node config | `get_item_config`, `get_item_parameters`, `get_all_nodes`, `get_node`, `get_node_config` |
| Views | `get_all_views`, `get_view` |
| Plugins | `get_all_plugins`, `get_plugin`, `get_plugins_with_problems`, `get_plugins_with_backup`, `get_plugins_with_updates`, `get_plugin_dependency_graph` |

In Claude Code the tools are named like `mcp__plugin_jenkins-readonly_jenkins__get_build`; in Codex they belong to the
`jenkins` MCP server.

## How to work

- Jobs are often multibranch: the full name is `<folder>/<repo>/<branch>`, and a `/` inside a branch name is written as
  `%2F`. Find the item first (`query_items` or `get_item`), then go to its builds.
- Look at the last build first (`get_build`); open older builds only to compare.
- Console output can be long: page through it with `offset` and `limit`, find the failing stage and quote the first error
  lines.
- `get_build_parameters` shows what a build was started with: branch, target environment, commit.
- Answer with: the job's full name, the build number and result, the failing stage, the first error line, the commit or
  branch and the parameters it used, a link to the build, and what you could not see. Say which tool call each claim
  comes from. When the data does not settle a question, say so instead of guessing.

## Secrets in what you read

Console logs, build parameters and job configs can contain secrets: keys inside URLs, passwords passed as parameters,
tokens echoed by a script. Never copy a secret value into an answer, file, commit, ticket or chat message. Say where it
is (job, build, line or parameter name) and suggest that the user rotate it.
