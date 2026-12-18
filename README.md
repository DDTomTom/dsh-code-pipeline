# DSH Code Pipeline

[简体中文](README.zh-CN.md)

DSH Code Pipeline is an experimental plugin for DeepSeek Harness. It splits a coding task into stages so you can give implementation and review to different models. A floating panel shows what each stage did, which files the reviewer read, and whether an independent check passed.

If you usually ask one model to fix a bug and then ask another to check its work, the plugin keeps those steps in one run.

## Install

You need a working DeepSeek Harness (DSH) desktop or web profile, version `0.2.1-rc.2` or later, and access to the models you plan to use.

1. Clone the complete repository on the machine running DSH.

   ```sh
   git clone https://github.com/DDTomTom/dsh-code-pipeline.git
   ```

2. Use the built-in DSH `plugin_manager` tool with the `install_bundle` action. Replace the example path with the absolute path to the cloned directory.

   ```json
   {
     "action": "install_bundle",
     "target": "/absolute/path/to/dsh-code-pipeline"
   }
   ```

3. Reload the DSH page. If the panel does not appear in the lower right, restart the desktop app.
4. Open **Stage models** with the gear icon. Choose models available to your accounts, then select **Save**. The globe button switches between English and Chinese.

The defaults in [cordis.patch.yml](cordis.patch.yml) use OpenAI, Anthropic, and DeepSeek account routes. The plugin relies on DSH for credentials. Model calls can count against your provider quotas.

## Try it on a small change

Open a disposable working copy of a project you trust. In a DSH session, send `/pipeline routes` to check whether the configured models appear in the catalog. This check does not call a model or confirm that your account can use it.

For a Node.js project with a test script, try a request like this.

> Fix the CSV parser so it preserves leading zeros in invoice IDs. Add a regression test for `0017`, run `npm test`, and leave the changes uncommitted.

Expand **Workspace facts** to inspect the changed files. Open **Independent check** to see the command and the end of its output. The reviewer should be able to point to the change and the regression test.

**Include the test command in your request.** Without one, the default check is `git diff --check`, which catches whitespace problems and conflict markers. It cannot tell you whether a feature works.

## Choose when the pipeline runs

Send the commands below as separate messages in DSH. Session overrides survive a restart. The panel slider sets a global default for sessions without an override.

| Session command | Effect |
| --- | --- |
| `/pipeline auto` | Route explicit requests to change code. Leave discussion and read-only questions alone. |
| `/pipeline manual` | Discuss the task until you explicitly ask to start implementation. |
| `/pipeline always` | Route every turn, including questions. |
| `/pipeline off` | Disable the routing prompt for this session. |
| `/pipeline status` | Show the current mode. |
| `/pipeline routes` | Look up the configured models in the DSH catalog. |

The panel offers **Off**, **Auto**, and **Every turn**. The `manual` option is available through the session command.

## What happens during a run

1. The first stage identifies the goal, acceptance criteria, and risks. A material ambiguity can pause the run for clarification.
2. Complex changes get a read-only plan and design. The implementation stage edits files and runs checks.
3. The host collects the Git status, diff statistics, and current commit when available. A separate reviewer reads the relevant files and reports evidence against the original request.
4. The host runs the independent check. The default configuration allows one repair attempt. If you explicitly request diagnosis, the configured diagnostic model can inspect a failed attempt before a final repair and review.

The `code_pipeline` tool's `mode` argument controls the depth of **one run**. It is separate from the session commands. Use `auto` for classification, `simple` to skip classification, planning, and design, or `complex` to require planning with the standard stages enabled.

The optional `checkCommand` must appear literally in the task. Supported commands are `node --test`, `npm test`, `pnpm test`, `pytest`, `cargo test`, and `go test ./...`. If you supply `checkWorkdir`, name that directory in the request too.

| Result | How to read it |
| --- | --- |
| `reviewed_with_check` | The host verified review evidence and the independent command succeeded. Check which command ran. |
| `reviewed_unverified` | Evidence is incomplete. Inspect the run before relying on the result. |
| `not_verified` | The review or check still has unresolved findings. |

## Panel and local state

- Click a stage to inspect its output. **History** shows up to 50 completed runs. **Summary** asks the configured model to explain a run in plain language.
- **Stop** ends a running task. The default time prompts appear after 20 minutes and again after a further 120 minutes. An unanswered prompt continues the run after three minutes.
- **Stage models** lets you choose a provider, model, and supported reasoning level for each stage. A disabled review stage changes what can be verified. Saved overrides persist across restarts.

The default state directory is `~/.dsh/code-pipeline/`. It holds `routes.json`, `default-mode.json`, `session-modes.json`, and `history.json`. DSH keeps the underlying session logs. Clearing the panel history leaves those sessions in place.

## Limits and development

The executor can run shell commands and repository scripts. Use DSH's workspace permissions and sandbox controls, and review unfamiliar scripts before running them. The plugin does not enforce a per-task spending limit or resume an interrupted run after a restart.

For development, use Node.js 18 or later and run `npm test` in the repository root. The [test suite](test/) uses the built-in Node test runner. No third-party npm packages are required to run it.

To uninstall, remove `@local/dsh-code-pipeline` in DSH. Keep the local state directory if you want to preserve settings and history.

[MIT license](LICENSE)
