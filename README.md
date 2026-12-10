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
| 4 | Agent instructions | the `jenkins-readonly` skill | the agent asking for or improvising a write action |

Layers 2-4 only guard the MCP path. An agent that has a shell and can see the token (for example in its environment) can
still call the Jenkins API directly; only layer 1 stops that. Use a read-only account whenever you can get one.

## 1. Get a token

Each user gets their own; nothing is shipped in this repository.

1. Preferred: ask your Jenkins admin for a read-only account (or a read-only role for yours). It needs Overall/Read,
   Job/Read and View/Read; Job/ExtendedRead lets it read job configs. It must have none of Job/Build, Job/Cancel,
   Job/Configure, Run/Replay, Run/Update, Agent/Configure, Overall/Administer.
2. Log in to Jenkins as that account, open your name (top right) > Security (or Configure on older versions) > API Token >
   Add new token, and copy the token.
3. Set three environment variables for your user, not inside a project:

   | Variable | Value |
   |---|---|
   | `JENKINS_URL` | `https://jenkins.example.com` |
   | `JENKINS_USERNAME` | the Jenkins user name |
   | `JENKINS_PASSWORD` | the API token (not your password) |

   Optional:

   | Variable | Default | Meaning |
   |---|---|---|
   | `JENKINS_TIMEOUT` | `60` in Claude Code; set it yourself for Codex (mcp-jenkins alone defaults to `5`) | seconds per Jenkins request |
   | `JENKINS_VERIFY_SSL` | `true` | `false` only for a Jenkins with a self-signed certificate you trust |

   Windows (PowerShell, then restart the terminal and the agent):

   ```powershell
   [Environment]::SetEnvironmentVariable("JENKINS_URL", "https://jenkins.example.com", "User")
   [Environment]::SetEnvironmentVariable("JENKINS_USERNAME", "you", "User")
   [Environment]::SetEnvironmentVariable("JENKINS_PASSWORD", "<api token>", "User")
   ```

   macOS / Linux: `export` the three variables in your shell profile.

You also need [uv](https://docs.astral.sh/uv/) (`uvx` starts the server).

## 2a. Claude Code

```
/plugin marketplace add ku113p/jenkins-readonly
/plugin install jenkins-readonly@jenkins-readonly
```

Restart Claude Code. The plugin brings the MCP server (with `--read-only`), the hook that blocks the seven write tools and
the skill.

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

1. Copy the `[mcp_servers.jenkins]` block from [codex/config.toml](codex/config.toml) into `~/.codex/config.toml`. It
   starts the server with `--read-only`, exposes only the read tools (`enabled_tools`) and denies the write ones
   (`disabled_tools`).
2. Copy the skill folder `skills/jenkins-readonly` to `~/.agents/skills/jenkins-readonly` (or to `.agents/skills/` of a
   project).

## 3. Check it

Ask the agent: "list the Jenkins tools you have". You should see only `get_*` tools and `query_items`. If `build_item`,
`stop_build` or any other write tool shows up, stop and fix the setup before using it.

Then try something real: "why did the last build of `<job>` fail?".

## Upgrading mcp-jenkins

The write tool list above is the one of mcp-jenkins 3.5.0. Before changing the pinned version, check which tools the new
version tags `write` and update the hook, the Codex lists and the skill.

## License

MIT
