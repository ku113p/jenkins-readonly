# jenkins-readonly

Read-only Jenkins access for coding agents: Claude Code (as a plugin) and Codex (as a config snippet and a skill).

The agent can find jobs, read builds, console logs, parameters, test reports, the queue, job and node configs, views and
plugins. It cannot start, stop, rebuild, cancel, approve or reconfigure anything.

It is built on the open-source [mcp-jenkins](https://pypi.org/project/mcp-jenkins/) server (MIT), pinned to 3.5.0.

Unofficial, not affiliated with the Jenkins project.

## Why read only is mandatory

A Jenkins API token carries its owner's rights. With a normal developer account that means starting deploys, aborting
other people's builds, approving pipeline inputs and often running Groovy on the controller, which can read every stored
credential. An agent that misreads one request can do any of that in a second. Do not install this without the read-only
setup below, and do not remove any part of it.

## The layers, and what each one really stops

| # | Layer | Where | Stops |
|---|---|---|---|
| 1 | A Jenkins account without write permissions | Jenkins | everything, for any client: the only hard guarantee |
| 2 | `--read-only` | mcp-jenkins | the server does not offer its write tools at all |
| 3 | Write tools blocked | Claude Code: hook in this plugin; Codex: `enabled_tools` / `disabled_tools` | a write tool call even if layer 2 is switched off |
| 4 | Token kept out of the agent's shell | Claude Code: plugin settings in the system credential store; Codex: `shell_environment_policy` | the agent finding the token in its environment and calling the API with curl |
| 5 | Agent instructions | the `jenkins-readonly` skill | the agent asking for or improvising a write action |

Layers 2-5 make the safe path the only easy one, but they are not a wall: an agent runs as you, so with enough effort it
could still reach the credential store or another process's environment. Only layer 1 stops that. Use a read-only
account whenever you can get one.

## 1. Get a token

Each user gets their own; nothing is shipped in this repository.

1. Preferred: ask your Jenkins admin for a read-only account (or a read-only role for yours). It needs Overall/Read,
   Job/Read and View/Read; Job/ExtendedRead lets it read job configs. It must have none of Job/Build, Job/Cancel,
   Job/Configure, Run/Replay, Run/Update, Agent/Configure, Overall/Administer.
2. Log in to Jenkins as that account, open your name (top right) > Security (or Configure on older versions) > API Token >
   Add new token, and copy the token.

You also need [uv](https://docs.astral.sh/uv/) (`uvx` starts the server).

## 2a. Claude Code

```
/plugin marketplace add ku113p/jenkins-readonly
/plugin install jenkins-readonly@jenkins-readonly
```

When the plugin is enabled, Claude Code asks for its settings:

| Setting | Required | Meaning |
|---|---|---|
| Jenkins URL | yes | `https://jenkins.example.com` |
| Jenkins user name | yes | the account the token belongs to |
| Jenkins API token | yes | the token (not the password); masked and kept in the system credential store, not in `settings.json` |
| Request timeout, seconds | no, `60` | seconds per Jenkins request |
| Verify the TLS certificate | no, `true` | off only for a Jenkins with a self-signed certificate you trust |

Change them later with `/plugin configure jenkins-readonly@jenkins-readonly`, or from a terminal with
`claude plugin configure jenkins-readonly@jenkins-readonly --values-stdin < values.json` (a JSON object of string values
keyed `jenkins_url`, `jenkins_username`, `jenkins_api_token`, `jenkins_timeout`, `jenkins_verify_ssl`). Restart Claude
Code after a change.

The plugin brings the MCP server (with `--read-only`), the hook that blocks the seven write tools and the skill. The
token goes only to the MCP server: no environment variable, nothing in the shell the agent runs commands in.

Optional extra layer: deny the write tools in `~/.claude/settings.json` as well:

```json
{
  "permissions": {
    "deny": [
      "mcp__plugin_jenkins-readonly_jenkins__build_item",
      "mcp__plugin_jenkins-readonly_jenkins__stop_build",
      "mcp__plugin_jenkins-readonly_jenkins__cancel_queue_item",
      "mcp__plugin_jenkins-readonly_jenkins__submit_input",
      "mcp__plugin_jenkins-readonly_jenkins__set_item_config",
      "mcp__plugin_jenkins-readonly_jenkins__set_node_config",
      "mcp__plugin_jenkins-readonly_jenkins__run_groovy_script"
    ]
  }
}
```

## 2b. Codex

Codex has no settings store for a local MCP server, so it takes the values from environment variables and keeps them out
of the agent's shell.

1. Set the environment variables for your user, not inside a project:

   | Variable | Value |
   |---|---|
   | `JENKINS_URL` | `https://jenkins.example.com` |
   | `JENKINS_USERNAME` | the Jenkins user name |
   | `JENKINS_PASSWORD` | the API token (not your password) |
   | `JENKINS_TIMEOUT` | optional, seconds per request; set `60` (mcp-jenkins alone defaults to `5`) |
   | `JENKINS_VERIFY_SSL` | optional, `false` only for a Jenkins with a self-signed certificate you trust |

   Windows (PowerShell, then restart the terminal and Codex):

   ```powershell
   [Environment]::SetEnvironmentVariable("JENKINS_URL", "https://jenkins.example.com", "User")
   [Environment]::SetEnvironmentVariable("JENKINS_USERNAME", "you", "User")
   [Environment]::SetEnvironmentVariable("JENKINS_PASSWORD", "<api token>", "User")
   [Environment]::SetEnvironmentVariable("JENKINS_TIMEOUT", "60", "User")
   ```

   macOS / Linux: `export` them in your shell profile.
2. Copy both blocks from [codex/config.toml](codex/config.toml) into `~/.codex/config.toml`:
   - `[mcp_servers.jenkins]` starts the server with `--read-only`, exposes only the read tools (`enabled_tools`), denies
     the write ones (`disabled_tools`), passes the variables to the server (`env_vars`) and lets the read tools run
     without a prompt (`default_tools_approval_mode = "approve"`);
   - `[shell_environment_policy.filters]` removes every `JENKINS_*` variable from the commands the agent runs, so the
     token is not in its shell. If you already have this table, add the line to it.
3. Copy the skill folder `skills/jenkins-readonly` to `~/.agents/skills/jenkins-readonly` (or to `.agents/skills/` of a
   project).

## 3. Check it

Ask the agent: "list the Jenkins tools you have". You should see only `get_*` tools and `query_items`. If `build_item`,
`stop_build` or any other write tool shows up, stop and fix the setup before using it.

Ask it to run `env | cut -d= -f1 | grep -i jenkins` in its shell: the answer should be empty.

Then try something real: "why did the last build of `<job>` fail?".

## Upgrading mcp-jenkins

The write tool list above is the one of mcp-jenkins 3.5.0. Before changing the pinned version, check which tools the new
version tags `write` and update the hook, the Codex lists and the skill.

## License

MIT
