# Sources

The [S] tags in SKILL.md cite these by date or short name ("docs", "60 million").

GitHub (fetched 2026-12-04 unless marked):
- Docs ("docs"): https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review, https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review, https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions, https://docs.github.com/en/copilot/tutorials/customize-code-review, https://docs.github.com/en/enterprise-cloud@latest/copilot/responsible-use/code-review
- REST review comments (replies, line/side rules, rate limits): https://docs.github.com/en/rest/pulls/comments
- Authors can't approve their own PRs (fetched 2026-12-05): https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews
- Changelog 2026-03-05 (agentic architecture): https://blog.github.com/changelog/2026-03-05-copilot-code-review-now-runs-on-an-agentic-architecture/
- Changelog 2026-06-02 (skills, MCP): https://blog.github.com/changelog/2026-06-02-shape-copilot-code-review-around-your-team/
- Changelog 2026-06-12 (no instruction size limit): https://blog.github.com/changelog/2026-06-12-copilot-code-review-new-configurations-and-controls/
- Changelog 2026-09-11 (shell tools, auto-resolution): https://blog.github.com/changelog/2026-09-11-auto-resolution-and-analysis-updates-in-copilot-code-review
- Changelog 2026-09-18 (open, resolved, previously missed): https://blog.github.com/changelog/2026-09-18-copilot-code-review-an-improved-review-experience/
- Changelog 2026-10-28 (Max, approvals): https://blog.github.com/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/
- Changelog 2026-11-06 (three-model Balanced, overview): https://blog.github.com/changelog/2026-11-06-copilot-code-review-api-management-and-review-overview-updates
- Changelog 2026-11-17 (Adaptive effort, secret detection, cross-repo context): https://blog.github.com/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/
- Engineering post 2026-11-30 (rosters, metrics, severity grader): https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
- "60 million Copilot code reviews and counting" (2026-03-05): https://blog.github.com/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/
- Community discussions: https://github.com/orgs/community/discussions/189767 (2026-03-16), https://github.com/orgs/community/discussions/190754 (2026-03-27), https://github.com/orgs/community/discussions/208330 (2026-09-20)
- GitHub CLI: `gh event listen --help` and `gh pr ready --help` (gh 2.106.1, read 2026-12-05)

Other review systems and research:
- Claude Code review docs (find, verify, rank, post; REVIEW.md; re-review scope): https://code.claude.com/docs/en/code-review.md, https://code.claude.com/docs/en/code-review-customize.md, https://code.claude.com/docs/en/code-review-pull-requests.md, https://code.claude.com/docs/en/ultrareview (fetched 2026-12-04)
- Claude Code dynamic workflows and model aliases (fetched 2026-12-05): https://code.claude.com/docs/en/workflows, https://code.claude.com/docs/en/model-config
- Anthropic "Bringing Code Review to Claude Code" (2026-03-09): https://claude.com/blog/code-review
- Adversarial Review, false consensus (2026-08-16): https://arxiv.org/abs/2608.18167
- "Go Home Copilot, You're Drunk" (2026-07-29): https://arxiv.org/html/2607.21997v2
- Google eng-practices: https://google.github.io/eng-practices/review/reviewer/looking-for.html and https://google.github.io/eng-practices/review/reviewer/comments.html
- Agent Skills specification (frontmatter fields, size guidance; fetched 2026-12-05): https://agentskills.io/specification
- Claude Code permission warning for a wildcard before the subcommand (fetched 2026-12-06): https://code.claude.com/docs/en/errors#has-a-wildcard-before-the-rest-of-the-command
- Claude Code usage: `/usage` and `/login` (https://code.claude.com/docs/en/commands), automatic continuation after a limit (https://code.claude.com/docs/en/interactive-mode), both fetched 2026-12-31. Sending `/usage` as a prompt is documented (https://code.claude.com/docs/en/agent-sdk/typescript); the 0 turns, the cost 0 and the text format are observed (v2.1.358, Windows and macOS, 2026-12-31 and 2027-01-01). So is `CLAUDE_CODE_EXECPATH`, which is not documented.
- Claude Code usage pause (fetched 2027-01-01): `CLAUDE_CODE_CHILD_SESSION` and `CLAUDE_CODE_SESSION_ID` (https://code.claude.com/docs/en/env-vars), usage bars up to 60 minutes old (https://code.claude.com/docs/en/costs), what auto-compaction keeps of a skill (https://code.claude.com/docs/en/skills), scripts outside the working folder (https://code.claude.com/docs/en/workflows), no 5-hour limit on verified Ultra accounts (https://support.claude.com/en/articles/17728952).
- Codex config reference (`sandbox_mode`, `sandbox_workspace_write`; fetched 2026-12-06): https://learn.chatgpt.com/codex/config-file/config-reference
- OpenCode permissions (fetched 2026-12-06): https://opencode.ai/docs/permissions/

Observed data (2026-12-04): Copilot reviews on 47 PRs created since 2026-09-01 in the public repos CommunityToolkit/Maui and TheCodeTraveler/AsyncAwaitBestPractices, read with `gh api` (REST reviews and comments, GraphQL review threads). Copilot's output from the CTM PRs is in `examples/`; the analysis is in `03-empirical.md`. GraphQL introspection (`requestCopilotCodeReview`, `CopilotCodeReviewEffort`, `ResolveReviewThreadInput`); the CTM `copilot_code_review` ruleset rule; `gh event listen --help` (gh 2.105.0).
