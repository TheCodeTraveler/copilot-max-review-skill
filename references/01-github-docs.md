# Copilot code review: GitHub official docs fact sheet (researched 2026-12-04)

## Source 1: https://docs.github.com/en/copilot/concepts/agents/code-review (fetched 2026-12-04) SOURCED
- Context: analyzes the entire repository ("full project context gathering"); cross-repo context (public preview) searches default branch of related public repos.
- Reads custom instructions, agent instructions and skills from the HEAD branch, not base.
- Agentic features: MCP servers (GitHub + Playwright MCP default on), repo skills; run on GitHub Actions; if Actions unavailable, falls back to more limited review.
- Optional scans (preview, off by default): dependency vulnerabilities (GH advisories, low severity not reported), license compliance. Manifests/lockfiles; not lockfile-only changes.
- CodeQL appears only in GitHub Code Quality (separate product), NOT in code review itself. Docs page does not say review runs linters. (page silent)
- Models: "carefully tuned mix of models, prompts, system behaviors"; no model switching.
- Effort: Lite (standard: bugs, security, style; fast), Balanced (default; higher-reasoning model for complex logic, security-sensitive, cross-service), Max (public preview; multiple high-reasoning models, most intensive), Adaptive (public preview; Copilot picks Lite/Balanced/Max by complexity+risk, never exceeds enterprise/org/repo max).
- Effort precedence: level set at request > level previously used on PR > requestor setting > repo > org > enterprise > built-in default Balanced. Overview comment shows effort used per run.
- Cost (AI credits, plus Actions minutes separately): Lite $0.05-1 (avg $0.25); Balanced $0.25-5 (avg $1.50); Max $1.50-25 (avg $10). Grows with PR size + custom instructions. Auto reviews bill PR author; manual bill requester; bot PRs bill org. Reviews blocked when budget exhausted.
- Automatic reviews: user settings and rulesets evaluated separately; PR reviewed if either enabled, only one review posted. Triggers: open PR, draft->open first time, each push (if "Review new pushes"), drafts (if "Review draft pull requests"). Without per-push, reviews once; re-request via Reviewers menu.
- Approvals: by default Copilot reviews do NOT count toward required approvals. When approvals enabled at repo+org+enterprise, Copilot can submit an approving review satisfying required-approval rule. Every review has an approval assessment in overview. New commits after approval dismiss it.
- Custom instructions: .github/copilot-instructions.md, .github/instructions/**/*.instructions.md, AGENTS.md (repo root), .github/skills/...; org-level instructions; Copilot Memory (repo-level facts). Page gives NO character limits.
- Limitations: "not guaranteed to spot all problems"; excluded: Gemfile.lock-style dependency files, logs, SVG.

## Source 2: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review SOURCED
- Request: Reviewers sidebar > Copilot > Request; `gh pr edit N --add-reviewer @copilot`; review usually < 30 s (Lite-era figure).
- Default review type is "Comment" (not Approve / Request changes). Overview has an approval assessment (does not itself count toward merge).
- Inline comments each have severity High/Medium/Low. Suggested changes applyable in clicks, batchable. Comments may cite skills / MCP server used. "Fix with Copilot" hands off to cloud agent.
- Re-review: not automatic after push unless ruleset "Review new pushes". Copilot may REPEAT comments you previously resolved or downvoted.
- Feedback: thumbs up/down per comment. Replies to Copilot comments are visible to humans, but Copilot cannot see them (page statement; note the 2026-09-18 changelog says it honors replies keeping an issue open - conflict, see open questions).
- Reads CLAUDE.md, GEMINI.md, REVIEW.md as well as AGENTS.md / copilot-instructions.md; from PR HEAD branch.
- Skills in .github/skills (names like `code-review` help). Env customizable via .github/workflows/copilot-code-review.yml, else copilot-setup-steps.yml.
- Tips: Lite for routine, Max for critical code; reference MCP items (issue keys) in PR description; REST API exposes review effort and comment severity.

## Source 3: https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions SOURCED
- applyTo glob in frontmatter, comma-separated multiple patterns. excludeAgent: "code-review" | "cloud-agent". Repo-wide + path-specific both apply. Multiple AGENTS.md allowed, nearest wins; or single CLAUDE.md/GEMINI.md at root.
- Setting "Use custom instructions when reviewing pull requests" (repo Settings > Copilot > Code review) default on.

## Source 4: https://docs.github.com/en/copilot/tutorials/customize-code-review SOURCED
- No char limit stated; ~1,000 lines per instruction file max. Start 10-20 specific instructions; headings/bullets/short imperatives; concrete good/bad examples; path-specific files; test on real PRs.
- Cannot: change comment formatting/UX/emoji, modify overview comment, block merges / change core functions, follow external links, vague asks ("be more accurate", "identify all issues" add noise). Non-deterministic.
- Related: https://blog.github.com/ai-and-ml/github-copilot/unlocking-the-full-power-of-copilot-code-review-master-your-instructions-files/ (same advice; suggests shortening files > 4,000 chars in its revision prompt).

## Source 5: Changelog 2026-06-12 https://blog.github.com/changelog/2026-06-12-copilot-code-review-new-configurations-and-controls/ SOURCED
- 4,000-char limit on copilot-instructions.md and *.instructions.md REMOVED. Content exclusion settings now respected (excluded paths not used in review). Org runner type config.

## Source 6: Changelog 2026-08-07 (GA of Lite/Balanced, replacing preview Low/Medium) and 2026-10-02 https://blog.github.com/changelog/2026-10-02-copilot-code-review-api-support-and-new-default-effort-level/ SOURCED (08-07 via search snippet only)
- REST + GraphQL request APIs with per-request effort. Balanced default effective 2026-09-28 (announced 2026-08-28); explicit Lite selections kept. Where to set: enterprise AI controls > Agents > Copilot code review; org/repo Copilot > Code review; personal Copilot settings.
- The page does NOT name the GraphQL mutation/REST path/effort enum.

## Source 7: Changelog 2026-09-18 https://blog.github.com/changelog/2026-09-18-copilot-code-review-an-improved-review-experience/ SOURCED
- Overview shows assessment, effort used, summary; persists prior PR summary and per-file summaries across pushes.
- Finding groups: Open (new commits' findings may carry `new` label), Resolved since last review (validated fixes), Previously missed (issues in existing/unchanged changes found on later pass; full details ONLY in overview, not inline - community discussion https://github.com/orgs/community/discussions/208330 asks for inline comments).
- Each finding has short title, severity, link to inline comment.
- Auto-resolution: Copilot honors a reply that keeps the issue open; resolves comments as "Won't Fix" or "Incorrect" based on later commits.
- Smart commit messages for batched suggestions.

## Source 8: Changelog 2026-10-28 https://blog.github.com/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/ SOURCED
- Max (public preview): several independent review agents across models from different providers; an aggregation agent reconciles findings, resolves disagreements, checks accuracy, merges into one review. Takes longer, more credits. Selectable per PR in Reviewers bar or as default; admins can cap max effort.
- Approvals GA; off by default; admins can restrict approvable file paths; new commit dismisses approval.

## Source 9: Changelog 2026-11-06 https://blog.github.com/changelog/2026-11-06-copilot-code-review-api-management-and-review-overview-updates SOURCED
- Balanced now uses THREE reviewer models plus a combining model. Failed/timed-out reviews retried once; fallback to another eligible model.
- Overview: findings at top; effort + surveys in footer; one "Files not reviewed" section (skipped + content-excluded); empty sections omitted; on later reviews unrelated findings collapsed then hidden; thumbs-down "Add a reason" options (disagree with approval assessment, too verbose, incorrect, nitpicky).
- AI credits consumed shown in agent session. Ruleset "Automatically request Copilot code review" supports a bypass list. Settings REST/GraphQL APIs; `reviewEffort` field on repository settings (schema per search snippet of GraphQL ref https://docs.github.com/graphql/reference/copilot).

## Other
- GraphQL mutation: a third-party post (startdebugging.net, 2026-10-14) claims per-request effort is not exposed in the published REST/GraphQL schema and suggests `requestReviewsByLogin` with botLogins `copilot-pull-request-reviewer[bot]`. Unverified (INFERRED/third-party). I did NOT confirm a `requestCopilotCodeReview` mutation exists.
- Budget exhaustion: reviews blocked (docs). Anecdotal third-party reports of silent drops/failure checks. No official runtime-budget-stop behavior found.
- Verdict strings ("Looks good", "Needs a closer look", "Changes recommended"): not in official docs I fetched; a search found no source for "Needs a closer look". Must be OBSERVED from real reviews, not SOURCED.
- Not found in docs: deterministic analyzers (CodeQL/ESLint) in code review. Docs say CodeQL is Code Quality, separate.
- "Hide outdated Copilot reviews": not confirmed in docs; 11-06 changelog says unrelated findings collapsed then hidden on later reviews (related).
- Style nits: docs say nothing explicit about ignoring style; Lite description includes "style issues"; thumbs-down reason "nitpicky" exists. Not confirmed as policy.

## Open questions
- Exact GraphQL mutation name and reviewEffort input for per-request effort (run introspection: `gh api graphql` __type(name:"Mutation")).
- Exact overview verdict wording; confirm from observed Copilot reviews on real PRs (OBSERVED, not docs).
- Runtime budget-stop behavior of Max: no official source found.
- Whether Copilot reads replies: how-to page says no, 09-18 changelog says it honors replies keeping issue open.
- "Max (adaptive)" label meaning: INFERRED = Adaptive selected, Max chosen; not documented explicitly.
- Whether linters/deterministic tools run inside the agent environment (INFERRED possible via setup steps workflow; not documented).
- 2026-08-07 GA changelog was read only via search snippet.
