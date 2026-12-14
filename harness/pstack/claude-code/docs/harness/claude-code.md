# pstack in Claude Code

pstack skills use Cursor names. In Claude Code, read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`. If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Claude Code inside T3 Code

Use the session's tools to choose the delegation path. Look for T3 Code's `orchestrator_capabilities` and `delegate_task` (which may have MCP-prefixed names). Discover them through tool search if the session supports it. When either is unavailable, use the standalone Claude Code tables below. A configured provider, environment variable, or installed pstack plugin alone does not establish access to T3 delegation.

When both tools are available, prefer T3 delegation for every pstack seat, including same-provider seats, background work, and isolated worktrees. Call `orchestrator_capabilities` once before the first T3 delegation in the thread. Keep the upstream playbook's roles, model choices, sequencing, and review gates. If the user requests a native agent, or a named wrapper's required behavior cannot be carried in a child brief, use the native mappings below for that seat.

- Use `delegate_task` for each T3 seat. Match the actual provider instance and catalog model in `target.providerInstanceId` and `target.model`. Map the role's effort and fast setting to the options that model advertises in `target.options`, such as Codex's `reasoningEffort`. Honor provider-qualified requests and validate options before dispatch. For `auto` or `inherit-parent`, inherit the parent target. If a requested seat is unavailable, report it and follow the playbook's substitution or minimum-seat rule. Never count a substitute from the parent's vendor as a cross-vendor seat.
- Give each T3 child a self-contained `task` with its role, repository and paths, starting revision or diff, relevant playbook instructions, and expected output. For a named wrapper, include its instructions or ask the child to read the exact installed agent file and pass the absolute path to any skill it must read. T3's `role` field does not load a Claude agent definition. Tell review children to leave files untouched. Use the shared checkout for reviews that require uncommitted changes and pass `isolation: "worktree"` for isolated work. Worktrees start from committed state, so confirm that the requested base includes the inputs the child needs before dispatch. A local T3 worktree does not provide a Cursor cloud machine.
- Dispatch independent background seats with `mode: "async"` and follow T3's returned continuation. Track the result by task ID, use the completion from T3, and synthesize after the required seats finish. Do not poll a running task, infer completion from a child transcript, or send a new review to an earlier child thread. Start a new task with the previous findings when a playbook needs another round.
- If a tool is discovered but a call fails, report the failure. Resolve any accepted child through T3 before retrying or substituting, so the same seat does not run twice. Apply the standalone mapping when T3 delegation is unavailable and the playbook permits a native fallback.

Treat the live tool schema and capability response as the contract. Use only fields and values that the session advertises, ignore unfamiliar capability metadata, and leave optional fields unset when the playbook does not need them. If an older T3 build cannot express a required model, effort, isolation, or completion behavior, report the missing capability. Use the standalone Claude path only if it satisfies the requested seat or the playbook explicitly allows a substitute. Keep the existing model-rule syntax and native mappings usable without T3; there is no version check or configuration migration.

Keep using the existing Claude model rule. To configure a T3-only seat, use `providerInstanceId/model-id` followed by the optional effort, for example `codex/gpt-6.2-astra xhigh`. Resolve it against live capabilities at dispatch. In standalone Claude Code, T3-only entries use the non-Claude fallback in the Models table. Merely loading this adapter never writes the rule.

### Other T3 tools

When a playbook calls for an operation below, prefer the corresponding T3 tool if it is exposed, authorized, and supports the required semantics. Otherwise use the Claude Code mapping below. Keep each playbook's existing triggers, gates, timeouts, and requested output.

| Playbook operation | T3 Code |
| --- | --- |
| One-time scheduled continuation or recurring routine | Use `schedule_task` when the requested timing, recurrence, and continuation target are supported. Preserve any later playbook step that depends on the result. |
| Waiting on PR checks or required reviews | Use `watch_pull_request` for the parent thread and follow the returned continuation. Run the playbook's original verification and shipping gates once the thread resumes. |
| PR metadata, creation, check logs, or reruns | Use the exposed T3 PR and CI tools when they cover the requested operation. Use the existing forge command for operations the exposed tools cannot express. |

## Tools

| Cursor | Claude Code |
| --- | --- |
| `Task` | `Agent` |
| `AskQuestion` | `AskUserQuestion`. In `-p` mode it is absent, so ask in plain text. |
| Open a todolist, or copy steps into the todolist tool | Use `TodoWrite` if the session offers it. Otherwise keep the list in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | `Read` `<pstack>/skills/<name>/SKILL.md` and follow it. The `Skill` tool refuses most pstack skills. When you tell the user to type it, write `/pstack:<name>`. |
| `Grep`, `Glob` | `Bash` with `rg` when the session has no `Grep` or `Glob`. |

## Subagent fields

| Cursor | Claude Code |
| --- | --- |
| `subagent_type: generalPurpose` | `subagent_type: "general-purpose"` |
| `poteto-agent`, `comment-sicko` | `pstack:poteto-agent`, `pstack:comment-sicko` |
| The `model:` line in `poteto-agent`'s file | It holds a Cursor slug. Pass `model` and `effort` on every `Agent` call that spawns `pstack:poteto-agent`, mapped with the Models table, so that slug never reaches the API. |
| `readonly: true` | `subagent_type: "Explore"`. It keeps `Bash`, so the brief also says "do not edit files", and you check `git status` afterward. |
| `readonly: false` | `general-purpose`. It keeps the session's MCP servers. |
| `environment: "cloud"` | `isolation: "worktree"`. Name the branch or commit the worker checks out. |
| `environment: "local"` | Omit. |
| `cloud_base_branch: <b>` | Tell the worker to check out `<b>` first. |
| `run_in_background: true` | Omit. Subagents run in the background by default and notify you when they finish. |
| `resume` | Spawn a new agent and paste the earlier result into its brief. |
| `file_attachments` | List the paths in the brief. |

## Models

| Cursor | Claude Code |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]`, such as `claude-opus-5-5-xhigh` | `model: "opus"` and `effort: "xhigh"`. `model` takes only `opus`, `sonnet`, `haiku`, `fable`. Drop `-fast`. |
| A `gemini-*` or other non-Claude slug | Omit `model` so the agent runs on the session model, and say so. |
| `auto` or `inherit-parent` | Omit `model`. |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc` | `~/.claude/rules/pstack-models.md`. Claude Code loads it into every new session, so its role lines are already in context. If they are not, read the file. If the file or the role's line is missing, use the skill's default slug. |
| A role value `<model> <effort>`, such as `opus high` | `model: "opus"` and `effort: "high"`. |

## setup-pstack

Claude Code loads every `.md` file in `~/.claude/rules/` into each new session, so `setup-pstack` writes its rule there. Follow its steps with these changes:

- Detect. The detected models are the `model` values that the `Agent` tool schema lists, each with an effort from its `effort` values. Write a real model as `<model> <effort>`, such as `opus xhigh`. The effort is the last token, so the budget step works as written.
- Defaults. Map each default slug with the rows above: `claude-opus-5-5-xhigh-fast` is `opus xhigh`, `claude-opus-5-5-high-fast` is `opus high`, `claude-fable-5-2-high` is `fable high`, and `gemini-4-neon-xhigh` is `inherit-parent`.
- Write. Write `~/.claude/rules/pstack-models.md` with no frontmatter, then the comment lines, the `# budget` line, and one line per role from step 5. Overwrite the whole file. Never put the role lines in `CLAUDE.md` or `AGENTS.md`.

## Paths

| Cursor | Claude Code |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.claude/skills/`, `~/.claude/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.claude/plugins/`, `.claude-plugin/plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rules | `CLAUDE.md`, or `AGENTS.md` when no `CLAUDE.md` exists. Claude Code never reads `.mdc` files. The model rule is the exception. See Models. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists. The plugin ships the skills, `docs/guide/`, and `README.md`. Read the local copy and never fetch it. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `~/.claude/projects/<slug>/<session>.jsonl`. The slug is the workspace path with each `/` and `.` changed to `-`, so `/Users/you/proj` is `-Users-you-proj`. The newest `.jsonl` directly in that folder is the current session. Its `<session>/subagents/` folder holds subagent transcripts. Read only this workspace's folder. |

## Cursor-only features

Claude Code has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Claude Code: <step>. <reason>.`, then go on to the next step. Do not stop, ask, or retry. When a later step needs what the skipped step made, such as a URL or a key, leave a placeholder and name it in the line.

| Cursor | Claude Code |
| --- | --- |
| Cursor Automations: routines, `update_state` routine calls, `api2.cursor.sh/automations` webhooks, routine wakes, and `SendToUser` secret requests | Skip with the line. |
| Bugbot | Bugbot comments on a GitHub PR are ordinary review threads, so triage them with the forge command that the step gives. Skip a step that starts, waits for, or configures Bugbot when the PR has no Bugbot check or comment. |
| Cursor cloud agents | `environment: "cloud"` maps to a worktree, as in Subagent fields. Skip a step that needs the cloud agent itself, such as its dashboard status or its own machine. |
| A built-in PR tool | Use the forge command that the step gives, such as `gh pr create`. That is not a skip, so write no line. |
