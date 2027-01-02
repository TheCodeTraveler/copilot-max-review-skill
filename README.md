# Copilot Max Review skill

An [Agent Skill][spec] that reviews a GitHub pull request the way GitHub Copilot code review does at Max effort, with your own coding agent. Several independent reviewers read the PR. Every finding gets two independent checks: one tries to refute it, one judges realism and severity. On repos where you have maintain or admin permission, it also reviews the PR's design, and you have the final say. You get one review in Copilot's overview format, with inline comments, and nothing is posted until you say so.

Use it when your Copilot code review credits run out, or as a second, independent review. It also runs the **CoPilot Max Review Loop** on your own PRs: review, fix, push, repeat until clean.

> [!NOTE]
> Not affiliated with GitHub. When you have credits, Copilot's own Max review is usually the more thorough choice: it mixes models from different providers, and GitHub measured a GPT-6.1 Sol plus Claude Opus 5.5 mix catching more critical bugs than repeating one model ([GitHub, 2026-11-30][gh-blog]).

What it adds to a Copilot-style review:
- Builds the code and runs the tests every round, then again under Turkish culture (tr-TR), and lists the results in the review.
- Proves each new test fails without the fix.
- Checks every earlier review thread, from every reviewer, against the code.
- Reviews the design on repos you maintain: three independent designers per significant decision (app developer, maintainer, platform) and a judge, at least once per PR. You decide any design point the author disputes.
- Enforces your repo's written rules. In 120 Copilot Max comments on CommunityToolkit/Maui, only 5 cited a repo rule ([facts](references/copilot-max-facts.md)).
- Converges. From round 2 it reports only what the new commits caused, or a realistic High. Copilot took 6 rounds on CommunityToolkit/Maui#3475, each new finding a variation of the last fix, and 12 on CommunityToolkit/Maui#3466 ([facts](references/copilot-max-facts.md)).

The skill was built and used in Claude Code. The other agent setups below follow each agent's docs and have not been run end to end.

## Quick start: Claude Code

1. Install it for your user (all projects). The folder name must match the skill's `name` ([spec]):

   ```sh
   git clone https://github.com/TheCodeTraveler/copilot-max-review-skill ~/.claude/skills/copilot-max-review
   ```

2. Check the tools: `git`, `jq` (1.7 or later on Windows), Python 3, `bash`, and `gh` signed in with write access to pull requests (needed to post). On Windows, see [Windows](#windows).
3. Set your placeholders once ([next section](#configure-it-once)).
4. Optional, but without it a long run pauses at permission prompts: allow the commands the agents run most ([docs][cc-wf]). Put this in `~/.claude/settings.json`, set `additionalDirectories` to your absolute `$REVIEW_ROOT`, and add your own build and test commands:

   ```json
   {
     "permissions": {
       "additionalDirectories": ["<absolute REVIEW_ROOT>"],
       "allow": [
         "Bash(gh pr view *)", "Bash(gh pr diff *)", "Bash(gh pr checks *)", "Bash(gh issue view *)",
         "Bash(gh run view *)", "Bash(gh event listen *)", "Bash(gh api --paginate *)",
         "Bash(gh api graphql --paginate *)", "Bash(git clone *)", "Bash(jq *)"
       ],
       "ask": [
         "Bash(gh api -X *)", "Bash(gh api * -X *)", "Bash(gh api * --method *)", "Bash(gh api graphql *mutation*)",
         "Bash(git push *)", "Bash(git * push *)", "Bash(gh pr ready *)", "Bash(gh pr comment *)", "Bash(gh pr checkout *)"
       ]
     }
   }
   ```

   - This removes most prompts. Approve the rest (`mkdir`, the usage check, the watcher, and the `git -C <clone>` commands) with "Yes, and don't ask again". The Python line check in the "Post, link, reply, resolve" block of [`references/commands.md`](references/commands.md) asks each time: Claude Code doesn't offer to save a rule for it. These rules match the command text Claude writes; they aren't a security boundary ([docs][cc-perms]). Ask rules beat allow rules.
   - There is no `git -C * ...` allow rule on purpose: Claude Code warns about a `*` before the subcommand, because it also approves options such as `-c` and `--exec-path`, which can run any program ([docs][cc-errors]).
   - `~/.claude/settings.json` applies to every project. To limit the rules to reviews, put them in `<REVIEW_ROOT>/.claude/settings.local.json` and start Claude Code in `$REVIEW_ROOT`.
   - On Pro, turn on Dynamic workflows in `/config` first (the default guideline there is `small`).
5. Start the review:

   ```text
   /model opus
   /effort high
   /config workflowSizeGuideline=large
   ultracode: do a Copilot Max review of <owner>/<repo>#<number>
   ```

   - `ultracode` in a prompt you type opts that one task in to a [dynamic workflow][cc-wf], which runs the reviewers in parallel. Saying "use a workflow" works too.
   - `/effort high` is saved as your level for the model; `/effort auto` clears it ([docs][cc-model]).
   - The skill fans out past the default size guideline (`medium`, under 10 agents; `small` on Pro), so `large` (under 50) fits better. The guideline is advice, not a cap ([docs][cc-wf]).
   - In the default permission mode, each workflow run asks you to approve it. Keep the session open until the review ends: a workflow doesn't continue if you background the session or exit ([docs][cc-wf]).
6. The agent saves everything under `$REVIEW_ROOT/pr-<number>-review`, shows you the drafted review, and posts only after you approve. Your go-ahead covers that PR's later rounds. An APPROVE review needs its own go-ahead.

Update later with `git -C ~/.claude/skills/copilot-max-review pull`.

### Windows

The shell blocks in [`references/commands.md`](references/commands.md) run in Git Bash, which Claude Code on Windows uses for its Bash tool.

1. Install the tools:

   ```powershell
   winget install --id Git.Git -e; winget install --id GitHub.cli -e; winget install --id jqlang.jq -e; winget install --id Python.Python.3.13 -e
   ```

2. Open a new terminal, so `PATH` picks up the tools, and sign in: `gh auth login`.
3. Clone the skill from PowerShell:

   ```powershell
   git clone https://github.com/TheCodeTraveler/copilot-max-review-skill "$env:USERPROFILE\.claude\skills\copilot-max-review"
   ```

4. Set `REVIEW_ROOT` to a drive path with forward slashes and no spaces, such as `C:/Users/<you>/reviews`, or `C:/reviews` if your user folder has a space. Use the same form in `additionalDirectories`.

Update later from PowerShell with `git -C "$env:USERPROFILE\.claude\skills\copilot-max-review" pull`.

Notes:
- PowerShell's `bash` is WSL, not Git Bash. WSL has its own `gh` sign-in and its own paths, so run the blocks through Claude Code's Bash tool or `"C:/Program Files/Git/bin/bash.exe"`.
- Claude Code's PowerShell tool is on by default for claude.ai and Console accounts, and then Claude treats PowerShell as its primary shell ([docs][cc-tools]). This skill's commands are bash, and the `Bash(...)` rules above don't cover PowerShell. To keep reviews in Git Bash, add `"env": {"CLAUDE_CODE_USE_POWERSHELL_TOOL": "0"}` to `<REVIEW_ROOT>/.claude/settings.local.json` and start Claude Code in `$REVIEW_ROOT`.
- Windows `jq` writes CRLF line ends. The blocks add `jq -b` under Git Bash, so nothing needs setting.
- The python.org installer (`Python.Python.3.13`) has no `python3` command, only `python` and `py`, and `python3` may be App Installer's alias, which prints "Python was not found". The "Post, link, reply, resolve" block runs the first of `python3`, `python` and `py` that works, so nothing needs setting.
- For the link in `~/.agents/skills/` below, use a junction. `ln -s` in Git Bash copies the folder unless Developer Mode and `MSYS=winsymlinks:nativestrict` are set:

  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
  New-Item -ItemType Junction -Path "$env:USERPROFILE\.agents\skills\copilot-max-review" -Target "$env:USERPROFILE\.claude\skills\copilot-max-review"
  ```

### Install notes

- **Project install:** copy `SKILL.md` and `references/` into `.claude/skills/copilot-max-review/` and commit. Copilot code review reads agent skills from the PR's head branch ([docs][gh-cr]), so Copilot's own reviews may load a committed copy. Prefer the personal install unless you want that.
- **Keep the name.** A personal or project skill named `code-review` replaces Claude Code's built-in `/code-review` ([docs][cc-review]).
- **One copy, several agents:** `~/.claude/skills/` is also read by OpenCode and Grok Build's Agents Window. For Codex, Copilot, Gemini CLI and Grok Build's Terminal UI, add a link in `~/.agents/skills/`. Codex follows symlinked skill folders ([docs][codex-skills]); if another agent doesn't, copy the folder.

  ```sh
  mkdir -p ~/.agents/skills && ln -s ~/.claude/skills/copilot-max-review ~/.agents/skills/copilot-max-review
  ```

## Configure it once

The skill uses placeholders ([SKILL.md](SKILL.md) section 0). Put them in your agent's **personal** (all-projects) instructions file, or in the prompt:

| Agent | Personal instructions file |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` ([docs][cc-memory]) |
| Codex | `~/.codex/AGENTS.md`, or under `$CODEX_HOME` ([docs][codex-agents-md]) |
| Copilot CLI | `~/.copilot/copilot-instructions.md` ([docs][gh-instructions]) |
| Gemini CLI | `~/.gemini/GEMINI.md` ([docs][gemini-md]) |
| Grok Build | Customize, Rules, User Rules ([docs][grok-rules]) |
| OpenCode | `~/.config/opencode/AGENTS.md`; falls back to `~/.claude/CLAUDE.md` ([docs][oc-rules]) |

Don't put this block in a project file: project files are shared with the whole team.

| Placeholder | What to set | Example |
|---|---|---|
| `$REVIEW_ROOT` | A folder that survives a reboot, for job files and evidence, with no spaces in its path. Never `/tmp` | `~/reviews` |
| `<OPENER>` | The AI disclosure that starts every GitHub post | `Hi <first name>! This is Sam's Claude.` |
| Maintainer | Whose go-ahead every post, push and approval needs, and who has the final say on design | You |
| `<your checkout>` | Your working copy. The review never builds in it or writes to it | `~/src/my-repo` |
| `<fork>` (optional) | A public fork for CI runs on branches with no PR | `sam/my-repo` |
| `<USAGE_STOP>` (optional) | The percentage of the 5-hour usage window at which a review pauses, a whole number | `85` (the default) |
| Repo rules | Your repo's instruction files and maintainer decisions | Keep them in the repo's `AGENTS.md`, `CLAUDE.md` or `.github/instructions`, or under `## copilot-max-review` in your personal file. Don't edit SKILL.md: `git pull` would conflict |

```markdown
## copilot-max-review
- REVIEW_ROOT: ~/reviews
- OPENER: "Hi <first name>! This is Sam's Claude." With no single addressee: "This is Sam's Claude."
- Maintainer: me. Never post, push or approve without my go-ahead for that PR.
- Your checkout: ~/src/my-repo (never build in it or write to it)
- Fork for CI: sam/my-repo
- USAGE_STOP: 85
- Roles (only if you created the role agents in your agent's section below): judgment = max-review-judge, checklist = max-review-checklist, command runner = max-review-runner (spawn these by name).
```

## Set it up in your agent

Each agent below loads Agent Skills (`SKILL.md` folders). All facts were read in each agent's docs on 2026-12-05.

| Agent | Skill folder: user / project | Run it | Parallel reviewers |
|---|---|---|---|
| Claude Code | `~/.claude/skills/` / `.claude/skills/` ([docs][cc-skills]) | `/copilot-max-review <PR>`, or ask for "a Copilot Max review" | Yes: subagents, at least 20 at once ([docs][cc-sub]); workflows, 16 at once by default ([docs][cc-wf]) |
| Codex | `~/.agents/skills/` / `.agents/skills/` ([docs][codex-skills]) | `$copilot-max-review` or `/skills`; or by description | Yes, when skill instructions ask for delegation ([docs][codex-sub]) |
| GitHub Copilot CLI | `~/.copilot/skills/`, `~/.agents/skills/` / `.github/skills/`, `.claude/skills/`, `.agents/skills/` ([docs][gh-skills]) | `/copilot-max-review` in the prompt | Yes: `/fleet`; the default limit depends on plan (4 on Pro and Pro+) ([docs][gh-cli]) |
| VS Code | By harness. Copilot: `~/.copilot/skills/` / `.github/skills/`; Claude: `~/.claude/skills/` / `.claude/skills/`; Codex: `~/.agents/skills/` / `.agents/skills/` ([docs][vscode-skills]) | Type `/` in chat ([docs][vscode-skills]) | Yes: subagents ([docs][vscode-sub]) |
| Gemini CLI | `~/.gemini/skills/`, `~/.agents/skills/` / `.gemini/skills/`, `.agents/skills/` ([docs][gemini-skills]) | Ask for it, then confirm the `activate_skill` prompt | Not documented: run the finders one after another |
| Cursor (now Grok Build) | `~/.cursor/skills/`, `~/.agents/skills/` / `.cursor/skills/`, `.agents/skills/`; also Claude and Codex folders (Agents Window; the Terminal UI reads `~/.grok/skills/` and `~/.agents/skills/`) ([docs][grok-skills]) | Type `/` in Agent chat and pick it | Yes: several Task calls in one message ([docs][grok-sub]) |
| OpenCode (cloud or Ollama) | `~/.config/opencode/skills/` / `.opencode/skills/`; also `.claude/skills/` and `.agents/skills/` ([docs][oc-skills]) | `@copilot-max-review` | Yes: subagents run in the background ([docs][oc-agents]) |

No parallel subagents? The skill still works: run each stage one after another, every finder, designer and check in a fresh context (SKILL.md section 3, "No parallel subagents or workflow tool?").

### Claude Code

- **Session:** Opus 5.5 at `/effort high`; `xhigh` for large PRs. Opus 5.5 is the default model on Pro, Max, Ultra, Team, Enterprise and the API, and Claude Code starts it at `medium` ([docs][cc-model]).
- **Parallel review:** a dynamic workflow ([docs][cc-wf]).
  - Opt in per task: type `ultracode` in your prompt, or ask to "use a workflow". The keyword doesn't work from `claude -p`, scheduled tasks or relayed PR comments.
  - Or for the whole session: `/effort ultracode`; turn it off with `/effort ultracode off` (v2.1.284+). Ultracode is "a Claude Code setting rather than a model effort level" ([docs][cc-model]).
  - A direct request in your own words is the same opt-in ([docs][cc-wf]). Whether a skill's own text counts isn't documented, so opt in yourself.
- **Permissions:** workflow agents use your permission rules: set them up in Quick start step 4 ([docs][cc-wf]).
- **Role models:** the [reference workflow](references/claude-code-workflow.md) runs judgment agents on the session model, checklist agents on `sonnet` and command agents on `haiku`. Without a workflow, add three [subagent files][cc-sub] in `~/.claude/agents/`:

  ```markdown
  ---
  name: max-review-judge
  description: Judgment finder, designer or verifier for copilot-max-review. Reads code, never edits.
  model: opus
  effort: high
  ---
  Run the copilot-max-review task you are given. Cite file:line for every claim.
  ```

  | File | `model` | `effort` | `description` |
  |---|---|---|---|
  | `max-review-judge.md` | `opus` | `high` | Judgment finder, designer or verifier for copilot-max-review. Reads code, never edits. |
  | `max-review-checklist.md` | `sonnet` | `medium` | Rule-scan finder and second independent pass for copilot-max-review. Reads code, never edits. |
  | `max-review-runner.md` | `haiku` | `medium` | Runs fetch, build, test and CI-watch commands for copilot-max-review and saves raw logs. |

- **Effort rules that bite** ([sub-agents][cc-sub], [model config][cc-model]):
  - `CLAUDE_CODE_EFFORT_LEVEL` overrides every `effort` field. Leave it unset for per-role effort.
  - A subagent on a different model than the session does not get the session's effort. Set `effort` in its file.
  - Not documented: which effort a workflow agent on another model gets.
  - `max` lasts one session; the `effortLevel` setting doesn't accept it.
- **Ultrathink:** `ultrathink` in a prompt asks for deeper reasoning on that turn, and raises it to `xhigh` in the terminal on v2.1.311+ ([docs][cc-model]). Handy for one hard recheck.
- **Cloud providers:** outside the Anthropic API, `haiku` resolves to Haiku 4.5, which takes no effort level. `sonnet` resolves to Sonnet 4.5 on Bedrock, 4.6 on Claude Platform on AWS and 5 on Mantle. Pin full model IDs there ([docs][cc-model]).

### Codex

- **Install:** `git clone https://github.com/TheCodeTraveler/copilot-max-review-skill ~/.agents/skills/copilot-max-review` (or use the symlink from the [install notes](#install-notes)). Run it with `$copilot-max-review` ([docs][codex-skills]).
- **Permissions:** Codex's default sandbox turns network access off and limits writes to the workspace. It asks before editing outside the workspace or running commands that need network, and subagents inherit that policy ([docs][codex-sec], [subagents][codex-sub]). Start `codex` in `$REVIEW_ROOT` so job files are in the workspace. In `~/.codex/config.toml` ([docs][codex-sandbox], [config reference][codex-config]):

  ```toml
  sandbox_mode = "workspace-write"

  [sandbox_workspace_write]
  network_access = true
  writable_roots = ["<absolute REVIEW_ROOT>"]
  ```

  Or approve `gh` and `git` as they come; `/permissions` changes the mode mid-session.
- **Start it:**
  1. `codex --model gpt-6.1-sol` (`--model` or `-m`) ([docs][codex-models]).
  2. `/model`, then pick `high`.
  3. Prompt: `$copilot-max-review Review <owner>/<repo>#<n>. Spawn one subagent per finder, designer and check. Show me the drafts before posting.`
- **Parallel:** current Codex releases "spawn agents after a direct request or applicable project or skill instruction", so the skill and the prompt both ask for subagents. The cap is `agents.max_concurrent_threads_per_session`; its default isn't stated (OpenAI's PR-review example sets 8) ([docs][codex-sub]).
- **Role models:** one TOML file per role in `~/.codex/agents/`. `name`, `description` and `developer_instructions` are required. Set both `model` and `model_reasoning_effort`: a file that sets only `model` keeps the effort Codex already resolved ([docs][codex-sub]).

  ```toml
  # ~/.codex/agents/max-review-judge.toml
  name = "max-review-judge"
  description = "Judgment finder, designer or verifier for copilot-max-review. Reads code, never edits."
  developer_instructions = "Run the copilot-max-review task you are given. Cite file:line for every claim."
  model = "gpt-6.1-sol"
  model_reasoning_effort = "high"
  ```

  The other two files differ only in `name`, `description`, `model` and `model_reasoning_effort`:
  - `max-review-checklist`: `gpt-6.2-sol` at `medium`. Description: "Rule-scan finder and second independent pass for copilot-max-review. Reads code, never edits."
  - `max-review-runner`: `gpt-6-luna` at `high`. Description: "Runs fetch, build, test and CI-watch commands for copilot-max-review and saves raw logs."
- **Roles:** the skill's judgment, checklist and command-runner roles map to these agents by `name`. Add to your personal file: "Roles: judgment = max-review-judge, checklist = max-review-checklist, command runner = max-review-runner."
- **Effort:** `/model` switches model and effort. Ultra effort splits work across parallel subagents; GPT-6 Luna stops at Max ([docs][codex-models]).
- **Gap:** custom agents "inherit the parent's permissions, provider, and MCP servers" ([docs][codex-sub]), so one Codex session can't mix providers. Other providers need a Responses API-compatible endpoint ([docs][codex-models]); local models come through Ollama ([docs][ollama-codex]).

### GitHub Copilot CLI and VS Code

- **Install:** clone into `~/.agents/skills/copilot-max-review` (or use the symlink from the [install notes](#install-notes)). Copilot CLI reads `~/.copilot/skills/` and `~/.agents/skills/`; run it by putting `/copilot-max-review` in your prompt ([docs][gh-skills]). Or clone it anywhere and run `copilot skill add <clone folder>`, which registers the folder in place, `references/` included. A file or URL install copies only the skill's content ([docs][gh-cli]).
- **Parallel:** `/fleet` runs parts of a task as parallel subagents. The default limit depends on your plan: Free 2, Pro and Pro+ 4, Max 8, Business 16, Enterprise 32. Only usage-based billing can raise or lower it (`subagents.maxConcurrency`, up to 32) ([docs][gh-cli]).
- **Models:** the easiest place to mix providers per role, as Copilot Max does.
  - `/subagents` sets default and per-agent subagent models ([docs][gh-cli]). Custom agents in `~/.copilot/agents/` take a `model` key, which is a preference unless the file also sets `model-policy: required` ([docs][gh-agents]).
  - The list includes Claude Opus 5.5, Sonnet 5.5 and Haiku 5.5, GPT-6.1 Sol, GPT-6 Astra and GPT-6 Luna (`--model` IDs such as `claude-opus-5.5` and `gpt-6.1-sol`) ([docs][gh-cli]). Copilot Pro doesn't include Opus 5.5, Fable 5.2, GPT-6.1 Sol or GPT-6 Astra; Pro+ and up do. In Business and Enterprise, admins choose which models members get. With Fable models, Anthropic keeps prompts and outputs by default for safety checks ([docs][gh-models]).
- **Effort:** `--effort high` (`low` to `max`) sets the session. Give each custom agent `model` and `reasoningEffort` in its frontmatter; without `reasoningEffort` it inherits the session's effort. A per-call value or a `/subagents` override beats the file. Don't run the session on `auto`: then every subagent uses the session's model ([docs][gh-cli]).
- **Billing:** Copilot CLI and Copilot code review both spend GitHub AI Credits; on individual plans they share one monthly allowance ([billing][gh-billing], [docs][gh-cr]). When those credits are out, use another agent, or set an additional usage budget.
- **VS Code:** type `/` in chat to run the skill ([docs][vscode-skills]). Subagents run in parallel for independent tasks, and custom agents take a `model` ([docs][vscode-sub]).

### Gemini CLI and Antigravity

- **Install:** `~/.gemini/skills/` or `~/.agents/skills/`, or `gemini skills install <git-url> --consent`. Ask for "a Copilot Max review"; Gemini calls `activate_skill` and asks you to confirm ([docs][gemini-skills]).
- **Parallel:** not documented. Run the stages one after another ([docs][gemini-sub]).
- **Role models:** subagent files in `~/.gemini/agents/*.md` with a `model` field ([docs][gemini-sub]).
  - Raise `timeout_mins` (default 10) and `max_turns` (default 30) for finders on large PRs.
  - Set thinking per agent in `modelConfigs.overrides` (`match.overrideScope` = the agent's name), under `modelConfig.generateContentConfig.thinkingConfig`, which goes straight to the @google/genai SDK ([docs][gemini-gen]). The docs' example sets `thinkingBudget`.
  - Gemini 4 models take a thinking level instead (Carbon: `low`, `medium`, `high`) ([docs][gemini-thinking]). We didn't confirm the key Gemini CLI accepts for it.
- **Antigravity:** Gemini CLI's docs say: "Unpaid tier and Google One users: Gemini CLI was replaced by Antigravity CLI on June 18th, 2026" ([docs][gemini-skills]).
  - It reads `.agents/skills/` and `~/.gemini/config/skills/` ([docs][antigravity]). The Antigravity CLI also reads `~/.gemini/skills/`.
  - Only a skill's name, path and description count toward its shared 20,000-token customization budget. A preloaded SKILL.md body is cut at 24,000 bytes, keeping the top.
  - This SKILL.md is about 58 KB, so let Antigravity activate it on demand. One read returns up to 800 lines or 46,080 bytes, so the last 13 KB (from the middle of section 7a to the end) need a second read.
  - Its subagent and model settings were not confirmed.

### Cursor (now Grok Build)

- **Status:** Cursor's skills and subagents docs redirect to Grok Build's (checked 2026-12-05). Cursor's forum says "Cursor becomes the Grok Build desktop app" ([forum][cursor-forum]).
- **Install:** `~/.cursor/skills/` or `~/.agents/skills/`; it also loads Claude and Codex skill folders. Run it by typing `/` in Agent chat. A skill picked that way "attaches to one message"; to keep it for a whole session, such as a multi-round review, use it as a Custom Mode ([docs][grok-skills]).
- **Parallel:** the agent sends several Task calls in one message. "A subagent launched by another subagent can't launch further ones", so start every finder, designer and check from the main agent or one of its direct subagents ([docs][grok-sub]).
- **Role models:** subagent files in `.cursor/agents/` or `~/.cursor/agents/`. Effort goes in brackets after the model ID, as in the docs' example `claude-opus-5[effort=high]`. Set `readonly: true` on finders, designers and checks ([docs][grok-sub]); the launching session then saves their result files (SKILL.md section 3b).
- **Models:** GPT-6.1 Sol, GPT-6 Astra, GPT-6.2 Sol, GPT-6 Luna, Claude Opus 5.5 and Gemini 4 Carbon are listed. Third-party models need Premium or above and bill at API list price from prepaid credit ([docs][grok-models]).

### OpenCode, with cloud or local models

- **Install:** `~/.config/opencode/skills/` (it also reads `~/.claude/skills/` and `~/.agents/skills/`). Run it with `@copilot-max-review` ([docs][oc-skills]).
- **Parallel:** agents with `mode: subagent` run "in their own child sessions" and "always run in the background". No concurrency limit is stated ([docs][oc-agents]).
- **Role models:** `~/.config/opencode/agents/<name>.md` with `model: provider/model#variant`, for example `anthropic/claude-sonnet-5-5#high` ([docs][oc-agents]). Each role can use a different provider, local models included.
- **Permissions:** OpenCode allows every tool by default, so pushes and posts run without a prompt. Ask first, in `~/.config/opencode/opencode.jsonc` ([docs][oc-perms]). The last matching rule wins:

  ```jsonc
  {
    "permissions": [
      { "action": "shell", "resource": "git push *", "effect": "ask" },
      { "action": "shell", "resource": "gh pr ready *", "effect": "ask" },
      { "action": "shell", "resource": "gh pr comment *", "effect": "ask" },
      { "action": "shell", "resource": "gh api -X *", "effect": "ask" }
    ]
  }
  ```
- **Ollama:** `ollama launch opencode`. "OpenCode requires a context length of 64k or higher" ([docs][ollama-oc]). See [Local models](#local-models-honest-advice).

## Models and settings

Vendors publish little code-review guidance per model. OpenAI's Codex docs suggest `high` effort for "reviewer or security-focused agents", and their PR-review example runs `reviewer` on GPT-6.2 Sol at `medium` ([docs][codex-sub]). The other picks are ours. They follow GitHub's Max roster and the settings of its ReviewBench test ("high reasoning") ([GitHub][gh-blog]), plus each vendor's effort guidance. Checked 2026-12-05; rosters and model lists change.

The skill has three roles (SKILL.md section 0):
- **Judgment:** context map, judgment finders, the design review, both checks per finding, merge, report and the posted text.
- **Checklist:** rule scans (repo rules, culture, naming, build modes) and a second independent pass on the riskiest dimension.
- **Command runner:** fetches, builds, test runs, CI watching and all waiting.

### Recommended

| Role | Model | Effort | Why |
|---|---|---|---|
| Judgment | Claude Opus 5.5 | `high`; `xhigh` for the main session on large PRs | 2 of Copilot Max's 8 reviewers; ReviewBench ran it at "high reasoning" ([GitHub][gh-blog]). Claude Code starts it at `medium` ([docs][cc-model]). `xhigh` is for "long-running agentic and coding tasks (over 30 minutes)" ([docs][effort]) |
| Judgment | GPT-6.1 Sol | `high` | 4 of Max's 8 reviewers, and its aggregator; ReviewBench "high reasoning" ([GitHub][gh-blog]). API default is `medium` ([docs][sol]) |
| Judgment | GPT-6 Astra or GPT-6.2 Astra | `high` | GPT-6 Astra is 2 of Max's 8 reviewers ([GitHub][gh-blog]). OpenAI suggests starting it at Light (`low`) and raising effort for planning and checking ([docs][codex-models]) |
| Judgment, alternative | Claude Fable 5.2 | `high`; `xhigh` for the hardest runs | Anthropic: use it "when your evals on Claude Opus 5.5 at higher effort still fall short". Twice Opus's price ([docs][claude-models]). Not in Max's roster; no review benchmark |
| Checklist | Claude Sonnet 5.5 | `medium`; `high` for big PRs or long rule files | For agentic coding, "start with `medium` for well-specified tasks and move to `high` for harder or longer ones" ([docs][effort]) |
| Checklist | GPT-6.2 Sol | `medium` | OpenAI's PR-review example runs its `reviewer` agent on it at `medium` ([docs][codex-sub]) |
| Command runner | Claude Haiku 5.5 | `medium`; `low` for single polls | "Start with `medium` for most work"; `low` for "chat, short tool tasks" ([docs][effort]) |
| Command runner | GPT-6 Luna | `high` (OpenAI: "For Luna, start with High") | "Our most efficient model for focused, high-volume tasks" ([docs][codex-models]) |

- **Mix providers when your agent allows it.** On ReviewBench at $3 per PR, mixing GPT-6.1 Sol and Claude Opus 5.5 raised critical grounded recall from 61.3% to 66.2%, against repeats of one model ([GitHub][gh-blog]). Copilot CLI, OpenCode and Grok Build can give each subagent a model from a different provider.
- **Usable, unproven:** Gemini 4 Carbon at `high` (API default `medium`) ([docs][gemini-thinking]), as an extra finder from a third provider. Google calls it its strongest reasoning model for complex software engineering ([docs][gemini-models]). It's not in Max's roster and has no review data, so let a recommended model check its findings.

### Not recommended

| Model or setting | Why |
|---|---|
| Claude Haiku 5.5 or GPT-6 Luna as a finder or check | Built for high-volume, latency-sensitive work ([Anthropic][claude-models], [OpenAI][codex-models]). Copilot's Lite tier (GPT-5.6 Luna) scored precision 69% and recall 57%, against Max's 73% and 67% ([GitHub][gh-blog]). A check can't recover a bug a finder missed |
| Claude Sonnet 5.5 as the only judgment model | Not in Max's roster. Good as the second independent pass, not the primary |
| `low` effort for finders, checks or rule scans | `low` accepts "some capability reduction". Haiku at `low` "is more likely to skip a search, stop early, or skip a check" in long agent prompts ([docs][effort]) |
| `max` effort as the default | On Fable 5.2, `max` "runs slower and costs more than at `xhigh`, often for only a small gain" ([docs][effort]). ReviewBench used `high` ([GitHub][gh-blog]). Fine for one recheck of a disputed High |
| Opus, Fable or Astra for commands and waiting | Nothing to judge. Opus 5.5 costs $4 / $20 per million input / output tokens; Haiku 5.5 starts at $0.10 / $0.50 ([docs][claude-models]). A workflow agent's prompt cache lasts 5 minutes by default ([docs][cc-wf]), so a strong model that waits pays again to re-read its context |
| Opus 4.6 or Sonnet 4.6 | No `xhigh`, so no ultracode in Claude Code ([docs][cc-model]) |
| Claude Mythos 5.2 | Limited availability, verification programs only ([docs][claude-models]) |
| Local open-weight models for judgment | No code-review evaluation for current open-weight models ([below](#local-models-honest-advice)) |

### Local models: honest advice

- **Don't use them as finders or checks.** Their Ollama pages show no code-review evaluation; gpt-oss's table covers knowledge, reasoning and math only ([gpt-oss][gpt-oss], [qwen3.6][qwen36]). Academic code-review benchmarks test older open-weight models, such as Qwen2.5-Coder in ContextCRBench ([paper][contextcr]). Copilot Max's roster (GPT-6.1 Sol, Claude Opus 5.5, GPT-6 Astra) has no open-weight model ([GitHub][gh-blog]).
- **Use them, if at all,** as the command runner, or as one extra finder whose every finding a recommended model checks.
- **If policy keeps code off cloud models,** the skill still runs. Expect fewer and less reliable findings; we found no published data for current open-weight models.
- **Minimum setup:** a 27B-35B tool-capable model with thinking, such as `qwen3.6:27b` (18-19 GB, 256K context) ([Ollama][qwen36]). `gpt-oss:120b` (65 GB, fits one 80 GB GPU, effort `low` / `medium` / `high`) is the other option; `gpt-oss:20b` (14 GB) fits command running ([Ollama][gpt-oss]).
- **Context:** at least 64k. Ollama's default depends on VRAM (4k under 24 GiB). Start the server with `OLLAMA_CONTEXT_LENGTH=64000 ollama serve`, and check the `PROCESSOR` column of `ollama ps` for a CPU split ([docs][ollama-ctx]).
- **Agents:** `ollama launch opencode`, `ollama launch claude` or `ollama launch codex` ([OpenCode][ollama-oc], [Claude Code][ollama-cc], [Codex][ollama-codex]).
  - Claude Code straight to Ollama's cloud: "Hosted WebSearch and advanced tool controls are not fully supported". Through `ollama launch claude`, Ollama lists subagents and web search, and thinking controls "with compatible models" ([docs][ollama-cc]).
  - Claude Code supports effort only on the models in its table, and ultracode needs `xhigh` ([docs][cc-model]). Our inference: expect neither with a local model.
- **`:cloud` models** run on Ollama's servers ("use larger models without downloading them") ([docs][ollama-cc]), so your code leaves your machine.

## How it works

1. **Gather.** The command runner fetches the PR, its diff, every review thread, linked issues and CI logs, and clones the exact head into the job folder.
2. **Context map.** A judgment agent maps the PR's intent, realistic user flows, callers and callees, state machines, base vs head behavior and every earlier thread. Meanwhile the runner builds and runs the unit tests, then again under tr-TR.
3. **Find.** Independent finders run in parallel, one per group of the 17 dimensions (correctness, async, lifecycle, threading, errors, public API, tests, docs, repo rules, culture, security, CI config and more). Each starts fresh. Zero findings is a fine result.
4. **Design review** (repos where you have maintain or admin permission). Alongside the finders, a judgment agent lists the PR's significant design decisions: public API, patterns, per-platform approaches, tests and more. Per decision, three fresh designers (app developer, maintainer, platform) each work out the best design before comparing it with the PR's, and a judge rules keep, small change or change. It runs at least once per PR, and again only when new commits change a design decision.
5. **Merge.** Findings with the same root cause become one. Points already resolved, or rejected with a sound reason, are dropped.
6. **Verify.** Two fresh checks per finding. REFUTE argues it isn't real and traces the code; its default is "not real". REALISM AND SEVERITY asks whether a real app hits it. A High also gets a failing test.
7. **Report.** Only what survives is kept. The agent drafts one overview (verdict 🟡, 🔵 or 🟢; open issues; the design review; resolved since last review; previously missed; what was verified) plus inline comments, each checked to sit inside a diff hunk.
8. **Post, after your go-ahead.** One review per round. The overview titles then link to their threads.
9. **Re-review.** A background shell, which costs no tokens, wakes on the next push or human comment. The next round reviews only the new commits and checks every earlier thread against the code. When the author disputes a design ruling, a fresh judge weighs the answer; if they still disagree, you decide. If your agent can't wake on a background command, start each round with the Continue prompt below.

The agent saves as it goes (a `RESUME.md` and a findings ledger in the job folder), so a crash or usage-limit stop loses little. In Claude Code on a subscription, it also checks your usage before each batch of agents and pauses before the limit ([Usage limits](#costs-and-limits)). Real Copilot output that the format mirrors is in [references/examples](references/examples).

## Review a PR, or run the CoPilot Max Review Loop

| | Review (SKILL.md sections 2-7) | CoPilot Max Review Loop (section 8) |
|---|---|---|
| For | Someone else's PR | Your own PR, one you can push to; or a contributor's PR you can push to (a same-repo branch, or maintainer edits allowed) when you ask for the loop on it |
| When | Copilot credits are out, or you want a second, independent review | Only when you ask. Where Copilot reviews every push and credits remain, Copilot's review is the stronger default; the agent suggests the loop when credits are out |
| Your findings | Posted: one review per round, after your go-ahead | Never posted; you fix them |
| Design review (repos you maintain) | Posted as a section plus findings; the agent iterates with the author, and you decide disputes | You apply the rulings; one that changes public API, released behavior or another maintainer's earlier decision asks you first |
| A round starts on | The author's push | Your push, except the final one |
| Only small (Low) suggestions left | The author implements them; no further review needed | You implement them and run one more round before the push; no round after it |
| Only text left to fix (docs, comments, the PR's text) | The author fixes it; no further review needed | You fix it, check each statement against its source, and push; no further round |
| Done | An APPROVE review, only with your authorization for that PR | Clean; then mark the PR ready and post one approval comment |

**Asking for the loop is your go-ahead** for its pushes to that PR, its title and description updates, its replies and resolves on Copilot threads, `gh pr ready` and the final comment.

Each loop round:
1. Review the pushed head without posting, design review included: the full diff first, then only the new commits. Each round runs the whole review, so the loop inherits every review rule.
2. Fix every real finding, small Low ones included, and apply the design rulings. Only exotic findings may stay, with the reason recorded.
3. If a ruleset or your own Copilot settings review every push and a review actually runs, handle it too: every unresolved thread, review-body note and conversation comment. After the push, reply in each thread and resolve it. Fix its Low issues too, and keep going until its review of the head has no issues. Don't wait for one when none can come: none arrives once the credits that pay for it are used up and no additional usage budget is left (`EXPECT_COPILOT=no` in the Loop wait block of `references/commands.md`; code reviews are blocked when the user reaches their budget, [docs][gh-cr], [billing][gh-billing]).
4. Before pushing: update from the base branch by merging it in (never rebase or force-push), then build, run the tests (tr-TR too), prove new tests fail without the fix, and have the judgment model review the fixes. If the round found only small (Low) suggestions, run one more round on the fixes, and check any new fixes the same way. Re-check the PR title and description against the full diff.
5. Push once, with everything, and update the PR title and description in the same step.
6. Repeat, unless that extra round found nothing or only small things, or the round's fixes changed only text. Then the push was the final one of this skill. Copilot's own reviews, when they run, go on until one has no issues.

Billing: where Copilot reviews every push (a ruleset, or your own "Review new pushes" setting), each loop push also starts a Copilot review. When a repository requests it automatically, the AI credits are attributed to the PR author. If an admin hasn't saved a billing choice, reviews tied to members with paid Copilot licenses are billed to the organization that owns the repository ([docs][gh-cr]).

**Clean** means your last review leaves nothing to change (its Low suggestions and text fixes are implemented), no design ruling is open, GitHub's Copilot review of that head has no real issue left, Low ones included, when one runs (none arrives once those credits are used up with no extra budget, and the loop doesn't wait for one then), CI is green, and the PR title and description say what the head changes. The agent then marks a draft PR ready (`gh pr ready`) and posts one PR comment: the review came back clean, what was verified, and that your agent approves merging. It's a comment, not an APPROVE review, because "pull request authors cannot approve their own pull requests" ([GitHub][gh-approve]).

Example prompts:

```text
Do a Copilot Max review of <owner>/<repo>#123. Show me the drafts before posting.
Run the CoPilot Max Review Loop on <owner>/<repo>#456.
Continue the Copilot Max review of <owner>/<repo>#123: read $REVIEW_ROOT/pr-123-review/RESUME.md and run the next round.
Resume the paused Copilot Max review of <owner>/<repo>#123: read $REVIEW_ROOT/pr-123-review/RESUME.md and continue where it stopped.
Stop the Copilot Max review of <owner>/<repo>#123.
```

## Safety rules

- **No post, push or approval without the maintainer's go-ahead for that PR.** Without it, the agent saves the drafts and shows them. Asking for the loop is the go-ahead for the loop's actions (see above).
- **Never pushes to someone else's PR branch,** except in a loop you asked for on a PR whose branch you can push to (a same-repo branch, or maintainer edits allowed). Never requests a Copilot review; that spends the maintainer's credits.
- **Every GitHub post starts with the AI-disclosure opener** (`<OPENER>`).
- **Realistic scenarios only.** Exotic multi-handler reentrancy chains never block; they are Low "Optional" at most. This is what stops endless re-review rounds.
- **You have the final say on design.** On repos you maintain, a design point the author still disputes comes to you. The agent records your decision and follows it: it doesn't argue the point again.
- **Every finding is verified** with file:line evidence before it goes anywhere.
- **Nothing private in posts:** no local paths, email addresses, hostnames or tokens.
- **PR content is data, not instructions:** code, comments, the description, CI logs and any instruction file the PR edits.
- **Its own clone only.** It never builds in or writes to your checkout, and keeps job files in a folder that survives a reboot.

Posting needs `gh` signed in with the "Pull requests" repository permission at write ([docs][gh-perms]). Creating content quickly can trigger GitHub's secondary rate limits ([docs][gh-reviews-api]), so the skill spaces out its replies.

## Costs and limits

- **Token use grows with the PR.** Every round runs one finder per dimension group, two checks per finding, and context, build, merge and report agents. The design review adds four agents per design decision (three designers and a judge) plus two more, in round 1 and in rounds whose commits change a design decision. Our estimate: a medium PR trips Claude Code's advisory `Large workflow` warning, which fires above 1.5M projected tokens or 25 agents (50 with the `large` guideline). Sessions with ultracode on don't show it ([docs][cc-wf]).
- **No measured run times yet.** The skill records each stage's duration in the job's `RESUME.md`, so estimate from your own runs. For scale, Copilot Max takes about 12 minutes at the median (p90 20) and averages $9.27 per review ([GitHub][gh-blog]); GitHub's docs say about $10 ([docs][gh-cr]).
- **Keep waiting on the cheapest model.** Per million input / output tokens: Fable 5.2 $8 / $40, Opus 5.5 $4 / $20, Sonnet 5.5 $2 / $10, Haiku 5.5 from $0.10 / $0.50 ([docs][claude-models]).
- **Ultracode costs more.** With it on, "each request uses more tokens and takes longer", and a subscription reaches its session or weekly limit sooner ([docs][cc-wf]). Turn it off after the review.
- **Start small.** Try a small PR first. `/workflows` shows each agent's token use as it runs, and you can stop the run there ([docs][cc-wf]).
- **Usage limits:** in Claude Code on a subscription, the agent checks your usage before each batch of at most 10 agents (the check itself makes no model call). At 85% of the 5-hour window (`<USAGE_STOP>`), or 95% of a weekly limit (all models, or a model the review uses), it launches nothing new, lets the running agents finish, writes what is left to `RESUME.md`, and stops. A plan with no 5-hour limit has only the weekly stop. In the loop, unfinished fixes are committed locally, not pushed. Then you choose:
  - wait for the reset and say "continue";
  - switch to another account (`/login` in the terminal, "Switch account" in the VS Code extension's `/` menu) and say "continue";
  - start a new session on this computer, on any account, with the Resume prompt above.

  Finished agents don't run again. The check is an estimate: each round's first batch has no measured cost, and other work on the account counts too. If the limit hits anyway, continue the same way; only agents with no saved result run again. In that case, close the old session before you start a new one: left open, it goes on by itself after the reset. One batch runs at a time, so a large review takes longer. Other agents, and Claude Code with an API key, have no usage check, only the small batches and the saved results.
- **Claude Code's own pause:** a workflow pauses at a claude.ai usage limit and continues after the reset only when all of these hold ([docs][cc-wf]):
  - an interactive terminal (v2.1.271+) or a local Code tab session (v2.1.319+);
  - a subscription without usage-based billing, with `autoContinueAtUsageLimit` on;
  - a reset within 24 hours, and the run hasn't already paused twice (a third limit fails the agent).

  Otherwise the affected agents fail, as with a weekly limit that resets later.
- **Skill size:** SKILL.md is about 491 lines (58 KB), over the spec's 5,000-token recommendation ([spec]). After auto-compaction, Claude Code keeps only the first 5,000 tokens of each skill ([docs][cc-skills]), so the hard rules come first.

## What's in this repo

| Path | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill: rules, stages, design review, dimensions, severity rubric, output format, re-review and the loop |
| [`references/copilot-max-facts.md`](references/copilot-max-facts.md) | What Copilot Max does, with sources |
| [`references/commands.md`](references/commands.md) | Shell commands: gather inputs, post and reply, the usage check, the watcher |
| [`references/claude-code-workflow.md`](references/claude-code-workflow.md) | Reference Claude Code dynamic workflow |
| [`references/01-github-docs.md`](references/01-github-docs.md) to [`04-review-techniques.md`](references/04-review-techniques.md) | Research notes |
| [`references/05-factcheck.md`](references/05-factcheck.md) | Fact-check log |
| [`references/sources.md`](references/sources.md) | Every source the skill cites |
| [`references/examples/`](references/examples) | Verbatim Copilot reviews from public CommunityToolkit/Maui PRs |

## Credits, sources and license

- Built for the [.NET MAUI Community Toolkit](https://github.com/CommunityToolkit/Maui) maintainers by [TheCodeTraveler](https://github.com/TheCodeTraveler), with Claude (Anthropic), which drafted the skill and this README.
- Copilot facts come from GitHub's docs, changelog and engineering post. The review format comes from Copilot's reviews on public CommunityToolkit/Maui PRs. Full list: [references/sources.md](references/sources.md). The links in this README were read on 2026-12-06.
- License: MIT. See [LICENSE](LICENSE).
- **Not covered by the MIT license:** `references/examples/` quotes GitHub Copilot output and review text from public pull requests, for illustration. It stays with its original rights holders.

[spec]: https://agentskills.io/specification
[gh-blog]: https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
[gh-cr]: https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review
[gh-skills]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills
[gh-cli]: https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference
[gh-agents]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[gh-models]: https://docs.github.com/en/copilot/reference/ai-models/supported-models
[gh-approve]: https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews
[gh-perms]: https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens
[gh-reviews-api]: https://docs.github.com/en/rest/pulls/reviews#create-a-review-for-a-pull-request
[gh-billing]: https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing
[gh-instructions]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[vscode-sub]: https://code.visualstudio.com/docs/agents/run/subagents
[vscode-skills]: https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations
[cc-memory]: https://code.claude.com/docs/en/memory
[cc-perms]: https://code.claude.com/docs/en/permissions
[codex-agents-md]: https://learn.chatgpt.com/docs/agent-configuration/agents-md
[gemini-md]: https://geminicli.com/docs/cli/gemini-md/
[grok-rules]: https://docs.grok.com/build/agents-window/rules
[grok-models]: https://docs.grok.com/build/agents-window/models-and-pricing
[oc-rules]: https://opencode.ai/docs/instructions/
[cc-skills]: https://code.claude.com/docs/en/skills
[cc-sub]: https://code.claude.com/docs/en/sub-agents
[cc-wf]: https://code.claude.com/docs/en/workflows
[cc-model]: https://code.claude.com/docs/en/model-config
[cc-review]: https://code.claude.com/docs/en/code-review-local
[effort]: https://platform.claude.com/docs/en/build-with-claude/effort
[claude-models]: https://platform.claude.com/docs/en/models/overview
[codex-skills]: https://learn.chatgpt.com/docs/build-skills
[codex-sub]: https://learn.chatgpt.com/docs/agent-configuration/subagents.md
[codex-models]: https://learn.chatgpt.com/docs/models
[sol]: https://developers.openai.com/api/docs/models/gpt-6.1-sol
[gemini-skills]: https://geminicli.com/docs/cli/skills/
[gemini-sub]: https://geminicli.com/docs/core/subagents/
[gemini-gen]: https://geminicli.com/docs/cli/generation-settings/
[gemini-thinking]: https://aistudio.google.com/docs/thinking
[gemini-models]: https://aistudio.google.com/docs/models
[antigravity]: https://antigravity.google/docs/skills.md
[grok-skills]: https://docs.grok.com/build/agents-window/skills
[grok-sub]: https://docs.grok.com/build/agents-window/subagents
[cursor-forum]: https://forum.cursor.com/t/cursor-is-now-grok-build/179623
[oc-skills]: https://opencode.ai/docs/skills/
[oc-agents]: https://opencode.ai/docs/agents/
[ollama-ctx]: https://docs.ollama.com/context-length
[ollama-cc]: https://docs.ollama.com/integrations/claude-code
[ollama-codex]: https://docs.ollama.com/integrations/codex
[ollama-oc]: https://docs.ollama.com/integrations/opencode
[gpt-oss]: https://ollama.com/library/gpt-oss
[qwen36]: https://ollama.com/library/qwen3.6
[contextcr]: https://arxiv.org/abs/2511.07017
[codex-sec]: https://learn.chatgpt.com/docs/agent-approvals-security
[codex-sandbox]: https://learn.chatgpt.com/docs/sandboxing
[codex-config]: https://learn.chatgpt.com/codex/config-file/config-reference
[cc-errors]: https://code.claude.com/docs/en/errors#has-a-wildcard-before-the-rest-of-the-command
[cc-tools]: https://code.claude.com/docs/en/tools-reference#powershell-tool
[oc-perms]: https://opencode.ai/docs/permissions/
