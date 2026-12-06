# 05 Fact-check log for PLAYBOOK.md (started 2026-12-04)

PLAYBOOK.md was the draft of SKILL.md; section numbers below refer to that draft. Command checks ran read-only against public CommunityToolkit/Maui PRs.
Checker: Opus 5.5 adversarial fact-checker subagent.
Tags: SOURCED (URL re-opened), OBSERVED (gh / evidence file), INFERRED (my reasoning).
Statuses: CONFIRMED / CORRECTED / SOFTENED / DELETED / ADDED.

## Section 1 claims

### C1 Max engine: independent agents, different providers, aggregation agent reconciles/resolves/double-checks, one review
- Source re-opened: https://blog.github.com/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/ (2026-10-28).
- Quote: Max "runs several independent review agents across models from different providers"; "An aggregation agent then reconciles their findings, resolves disagreements, and double-checks accuracy".
- Status: CONFIRMED.

### C2 Roster 4x GPT-6.1 Sol, 2x Claude Opus 5.5, 2x GPT-6 Astra, aggregated by GPT-6.1 Sol; same tools and prompt
- Source re-opened: https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/ (2026-11-30, Carderera de Diego and Defoin).
- Quote: "Every tier uses the same tools and review prompt." Roster confirmed.
- Status: CONFIRMED.

### C3 "One reviewer is enough to raise a finding"
- Same post: it says "Findings with fewer votes than a set threshold are suppressed" (voting combiner, Lite); threshold per tier not given; worked example uses a one-vote threshold as illustration only. Max uses agentic aggregation, not voting.
- Status: CORRECTED -> deleted the claim; replaced with "Lite combines by voting; Balanced and Max by an aggregation agent".

### C4 "The aggregator may read unchanged files to reject a false positive, and it filters low-severity nits"
- Same post: the unchanged-file check is a hypothetical example ("checked src/api/products.py"); nit filtering is "could filter out low-severity nits".
- Status: SOFTENED -> "can ... (the post's example)".

### C5 "No separate verification stage is described"
- Same post: verification is part of agentic aggregation; separate severity and addressed-labeling agents exist only for evaluation metrics.
- Status: CONFIRMED (added the note that grader agents are for evaluation).

### C6 Max metrics: precision 73%, recall 67%, 2.01 findings (High 0.75, Medium 1.09, Low 0.17), median 12.4 min (p90 20), ~$9.27
- Same post: precision 73, recall 67, F1 69, 2.01, .75/1.09/.17, avg $9.27, median $7.90, p90 20.0 min, critical addressed 76.3%. Median time: fetch summarizer said "12 minutes"; raw note 02 says 12.4. Re-check below.
- Sample differs: Lite/Balanced 1.4M PRs (Sep 16-Oct 7, incl. external); Max 30K internal GitHub/Microsoft reviews (Oct 2-7). CONFIRMED.

### C7 Severity grader: critical/moderate/low
- Same post, verbatim: "A critical comment is a concrete problem that should be fixed before merging"; "a moderate one is an issue that affects behavior but is unlikely to cause serious harm"; "a low severity comment is one that describes a minor improvement that can safely be deferred."
- Status: CONFIRMED (playbook paraphrase OK; "minor improvement" wording tightened).

### C8 Mixing families 66.2% vs 61.3%
- Same post: at about $3 per PR, mixing GPT-6.1 Sol + Claude Opus 5.5 raised "critical grounded recall" on ReviewBench from 61.3% to 66.2% (chart caption says est. 4.70 pts; text 4.9). Measured against best single model repeated.
- Status: CONFIRMED, wording made precise ("critical grounded recall on ReviewBench, at about $3/PR").

### C9 Approvals off by default; new commits dismiss
- 2026-10-28 changelog: "off by default"; "Admins can turn them on at the enterprise, organization, or repository level"; "If new commits are pushed after Copilot approves, the approval is dismissed." Every review has an approval assessment in the overview.
- Docs concepts page: approvals enabled at repo+org+enterprise; reviews do not count toward required approvals by default.
- Status: CONFIRMED.

### C10 Instructions read from HEAD branch
- Docs concepts page (re-opened 2026-12-04): "Copilot reads repository custom instructions, agent instructions, and agent skills from the head branch". Lists .github/copilot-instructions.md, .github/instructions/**/*.instructions.md, AGENTS.md, .github/skills/.
- Status: CONFIRMED. CLAUDE.md/GEMINI.md/REVIEW.md: to verify on use-code-review page.

### C11 Agentic: Actions runners, MCP GitHub + Playwright default, skills, Memory
- Docs concepts page: "The GitHub MCP server and Playwright MCP server are enabled by default"; "uses GitHub Actions to run the agentic capabilities"; Copilot Memory "can store useful details it has learned about a repository" (repo-level facts). Firewall/shell not on this page (check 2026-09-11 changelog).
- Status: CONFIRMED for this page's items.

### C12 Excluded: some lockfiles (Gemfile.lock), logs, SVG
- Docs concepts page: CONFIRMED. Content exclusion: per 2026-06-12 changelog (re-check).

### C13 Reads CLAUDE.md, GEMINI.md, REVIEW.md, from HEAD; default event COMMENT; severity labels
- Source re-opened: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review (no page date; fetched 2026-12-04).
- Quotes: "By default, Copilot leaves a "Comment" review, not an "Approve" review or a "Request changes" review."; "Copilot labels each comment with a severity level of "High," "Medium," or "Low""; reads "custom instructions from `CLAUDE.md`, `GEMINI.md`, and `REVIEW.md` files" from the head branch.
- Status: CONFIRMED.

### C14 Replies: docs conflict
- use-code-review page: replies "won't be visible to Copilot, and Copilot won't reply."; "Copilot may repeat the same comments again" after resolve/downvote.
- 2026-09-18 changelog (re-opened): a reply that keeps the issue open: Copilot "honors that reply" and does not auto-resolve.
- Status: CONFIRMED (conflict is real; playbook now names both sides).

### C15 Environment workflow; skills
- use-code-review page: `.github/workflows/copilot-code-review.yml` takes precedence over `copilot-setup-steps.yml`; skills in `.github/skills` (e.g. `code-review`). Not in playbook; ADDED one line (a reviewer should check whether the PR edits these, since Copilot would run them).

### C16 Request API
- use-code-review page: `gh pr create --reviewer @copilot`, `gh pr edit N --add-reviewer @copilot`; REST exposes "the review effort level of each review" and "the severity level of each comment when one is available" (field names not given). Field names in playbook are OBSERVED; verify via gh below.

### C17 applyTo / excludeAgent / AGENTS.md / CLAUDE.md
- Source re-opened: https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- Quotes: multiple applyTo patterns "separating them with commas"; excludeAgent: "Use either `"code-review"` or `"cloud-agent"`"; "the nearest `AGENTS.md` file in the directory tree will take precedence"; "a single `CLAUDE.md` or `GEMINI.md` file stored in the root". Setting "Use custom instructions when reviewing pull requests" default on. No character limit.
- Status: CONFIRMED. Playbook's sed `applyTo` extraction must handle comma-separated and quoted globs: CORRECTED the hint.

### C18 "60 million" post: 29% silent, "Silence is better than noise", memory, plan, linked issues
- Source re-opened: https://blog.github.com/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/ (redirect from github.blog), dated 2026-03-05.
- Quotes: "In the remaining 29%, the agent says nothing at all."; "Silence is better than noise."; "about 5.1 comments per review"; "maintain memory across reviews"; "explicit plan"; "reads linked issues and pull requests"; clusters repeated pattern errors into one unit; multi-line comments.
- Status: CONFIRMED. ADDED: clustering of repeated pattern errors into one comment (playbook lacked it). Date added to source list.

### C19 2026-09-11: shell tools behind firewall, builds/tests; auto-resolve on re-review
- Source re-opened: https://blog.github.com/changelog/2026-09-11-auto-resolution-and-analysis-updates-in-copilot-code-review (2026-09-11).
- Quotes: "the full set of shell tools from the Copilot SDK, running behind the Copilot agent firewall"; resolves its comment "during its rereview" when a pushed commit addresses it; "Feedback that is still outstanding stays open".
- Status: CONFIRMED.

### C20 2026-09-18: Open / Resolved since last review / Previously missed; `new` label; Won't Fix / Incorrect
- Source re-opened: https://blog.github.com/changelog/2026-09-18-copilot-code-review-an-improved-review-experience/ (2026-09-18).
- Quotes: previously missed = issues found "in your existing changes" on a later pass; section "includes the exact details of those comments, as they are not commented anywhere else"; Copilot can resolve with `Won't Fix` or `Incorrect` based on later commits.
- Status: CONFIRMED. NOTE: raw note 02 line 17 ("previously missed ... not described in any GitHub source") was wrong; 01 had it right. Playbook's tag for these sections changed from purely observed to [S 2026-09-18]. ADDED Won't Fix / Incorrect resolution reasons.

### C21 2026-06-12: instruction size limit removed; content exclusion; runner lock
- Source re-opened: https://blog.github.com/changelog/2026-06-12-copilot-code-review-new-configurations-and-controls/ (2026-06-12). "That limit has now been removed"; "now respects repository, organization, and enterprise-level Copilot content exclusion settings".
- Status: CONFIRMED. (customize-code-review tutorial still advises <= ~1,000 lines per file.)

### C22 2026-11-06: Balanced = 3 reviewers + combiner; retry once; overview footer; "Files not reviewed"; API
- Source re-opened: https://blog.github.com/changelog/2026-11-06-copilot-code-review-api-management-and-review-overview-updates (2026-11-06).
- Quotes: "Failed or timed-out reviews are retried once automatically"; "Skipped and content-excluded files share one 'Files not reviewed' section"; "Empty sections are left out"; "findings unrelated to your recent changes are collapsed and then hidden"; REST lets you "request reviews, choose their effort level".
- Status: CONFIRMED. ADDED to playbook: a "Files not reviewed" section in our overview (completeness).

### C23 2026-11-17: Adaptive effort; secret detection; cross-repo context
- Source re-opened (redirect): https://blog.github.com/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/ (2026-11-17).
- Quotes: Adaptive picks Lite/Balanced/Max by complexity and risk, capped; "Each review shows which effort level Adaptive picked." Secret detection (preview): "points out exposed credentials in review comments"; 500+ patterns plus LLMs. Cross-repo context (preview, public repos).
- Status: "Max (adaptive) = Adaptive picked Max" upgraded from [I] to [S]. ADDED: secret detection to the Security dimension (completeness gap).

### C24 2026-03-05 agentic architecture; 2026-06-02 skills + MCP
- Re-opened (redirects to blog.github.com): 2026-03-05: "agentic tool calling to gather broader repository context as needed (e.g., relevant code, directory structure, and references)"; runs on GitHub Actions. 2026-06-02: skills in `.github/skills/code-review/SKILL.md`; MCP config in repo settings.
- Status: CONFIRMED. github.blog URLs 301 to blog.github.com; updated source list to final URLs.

### C25 customize-code-review tutorial
- Re-opened: https://docs.github.com/en/copilot/tutorials/customize-code-review. Instructions cannot change comment format, add emoji, change the overview, block merges, follow external links; vague asks "add noise". ~1,000 lines max per file.
- Status: CONFIRMED (not in playbook body; no change needed).

## Observed-data checks (gh + evidence files, 2026-12-04)
- O1 REST fields: reviews carry `is_copilot_code_review` and `copilot_code_review_effort` ("max", null on quota failures); inline comments carry `is_copilot_code_review`, `copilot_code_review_severity` ("high"/"medium", null on author replies) and `copilot_code_review_sources`. CONFIRMED; ADDED `copilot_code_review_sources` and "filter by is_copilot_code_review".
- O2 Logins: reviews `copilot-pull-request-reviewer[bot]`; inline comments `Copilot` (REST); GraphQL `copilot-pull-request-reviewer`. CORRECTED (playbook only named the GraphQL one).
- O3 All 214 Copilot reviews in the sample are COMMENTED. CONFIRMED.
- O4 Verdicts by effort (recomputed): Max 🟡 41, 🔵 15; Max (adaptive) never 🟢; 🟢 only on Balanced (4), Lite (adaptive) (4) and old-format (9). CONFIRMED.
- O5 "🟡 = any open issue": 41 of 44 Max rounds with open issues were 🟡; 3 on #3344 (2026-11-07, very large PR) were 🔵 with 2 carried-over open issues, headline citing "omitted findings". SOFTENED ("almost always").
- O6 Budget stop: one Max review on #3344 ("The review remains incomplete because one or more reviewers received a runtime budget-stop instruction.", 🔵, No open issues). CONFIRMED (n=1).
- O7 Degraded note "Copilot was unable to run its full agentic suite in this review." CONFIRMED (#3331).
- O8 Inline comment stats: 120 Max comments, min 216, median 378, max 733 (recomputed from the mined review JSON). CONFIRMED. But they come from 14 PRs (13 from the mining pass + #3475), not 16 (#3474's comment was Balanced (adaptive)). CORRECTED.
- O9 Suggestion blocks: 0 of 120. CONFIRMED.
- O10 #3475: 6 Max (adaptive) rounds 2026-12-03T18:07Z -> 2026-12-04T15:52Z (21 h 45 m); open 4, 2, 0 (+1 previously missed, 🔵), 1, 3, 1. CONFIRMED.
- O11 #3466: 12 Max rounds 2026-12-01T09:52Z -> 2026-12-02T00:34Z = 14 h 42 m. CORRECTED "14.5 h" -> "under 15 h".
- O12 Category shares (~40% reentrancy etc.) are a keyword first-match classification by the research agent: re-tagged [I] (classification of observed data).
- O13 Ruleset: the CTM ruleset's `copilot_code_review` rule has `review_on_push: true`, `review_draft_pull_requests: true`. CONFIRMED.
- O14 GraphQL introspection: `requestCopilotCodeReview(input:{pullRequestId!, reviewEffort: CopilotCodeReviewEffort})`, enum LITE|BALANCED|MAX|ADAPTIVE. CONFIRMED. Also exist: `requestReviewsByLogin(botLogins:...)`, `rerequestReviews`: ADDED to the never-call list.
- O15 `resolveReviewThread` input: `threadId!` plus optional `resolutionReason: ADDRESSED|WONT_FIX|INVALID`; thread has `resolutionReason`, `startDiffSide`, `subjectType`, `isCollapsed`. ADDED resolutionReason to resolve command and threads query.

### C26 Community discussions
- https://github.com/orgs/community/discussions/189767 (2026-03-16, "Copilot Code Review generates new comments on every push, creating an endless fix-push-review loop"): 5 rounds 10/6/4/2/2 new comments, ~3 of ~24 useful; no staff reply. CONFIRMED.
- https://github.com/orgs/community/discussions/190754 (2026-03-27, "Re-reviews ignore prior conversation and repeat the same incorrect suggestions"): no staff reply. CONFIRMED. Note this supports the docs' "Copilot won't see replies" side of the conflict.
- https://github.com/orgs/community/discussions/208330 (2026-09-20, previously missed findings should be inline). CONFIRMED; date added to source list.

### C27 Research papers
- https://arxiv.org/abs/2608.18167 "Adversarial Review: Structured Disagreement for Grounded Agentic Code Review" (Qiu, Gill; 2026-08-16; ICML 2026 DL4C workshop): naive version shows "false-consensus failure mode"; explicit, evidence-grounded disagreement gave highest F1 on SWE-PRBench. CONFIRMED.
- https://arxiv.org/html/2607.21997v2 "Go Home Copilot, You're Drunk" (Cynthia, Widyasari, Roy, Zhang, Lo; 2026-07-29): 470 unresolved discussions across Copilot, Cursor, Codex. Most common non-adoption reason overall = "Intentional Design Decision" (112; 55 Copilot), tied to missing project context; "Factually Wrong or False Positive" 63 across ALL agents (not Copilot-only); hallucinated 4. Raw note 02 ("biggest rejection category false positives") was WRONG. Playbook did not repeat it. ADDED (completeness): refute lens must check whether the flagged behavior is an intentional design decision (PR body, issue, code comment, maintainer statement).

### C28 Claude Code Code Review docs
- https://code.claude.com/docs/en/code-review.md (fetched 2026-12-04): Find -> Verify -> Rank (dedupe, severity) -> Post; "a review works from reading the diff and the surrounding code, without building or running your code"; REVIEW.md read "from the base or default branch and never from the pull request's own changes". CONFIRMED (supports playbook's "BASE rules decide").
- https://code.claude.com/docs/en/code-review-customize.md: "behavior claims need a `file:line` citation in the source, not an inference from naming"; finders AND verifiers receive REVIEW.md; nit cap example "at most five". CONFIRMED.
- https://code.claude.com/docs/en/code-review-pull-requests.md: severities Important / Nit / Pre-existing; next review "reads the replies on its earlier findings, and can resolve the thread or post one follow-up reply"; later reviews focus on changes and state counts "outside the scope of this re-review and not posted". CONFIRMED. ADDED: say in our overview how many findings were left out and why.

### C29 Optional dependency vulnerability + license scans; cross-repo context; Memory
- Docs concepts page (re-opened): "The scans are in preview and are off by default"; dependency scan "checks for GitHub-reviewed advisories" (low severity not reported); license scan vs built-in allowed list; manifests (package.json, pyproject.toml, go.mod) and transitive deps changed in a lockfile; no lockfile-only runs. Cross-repo: "can search the default branch of related public repositories". Memory: repository-level facts.
- Status: ADDED to playbook (Security/dependencies dimension: new or bumped packages -> `gh api /repos/{o}/{r}/dependency-graph/compare/BASE...HEAD` or advisories check; license). Memory analogue: read recent review threads on the same files in other PRs.

## Command checks (read-only, 2026-12-04, gh 2.105.0)
- K1 `gh pr view --json number,...,closingIssuesReferences` on #3475: all fields valid (head 6e455731, base ad41a507, closes #3248). CONFIRMED.
- K2 Threads GraphQL with `--paginate --slurp` and `$endCursor`: runs, 11 threads; fields valid. Introspection shows thread also has `resolutionReason`, `startDiffSide`, `subjectType`, `isCollapsed`, `originalStartLine`. ADDED resolutionReason + startDiffSide + subjectType.
- K3 `GET pulls/{n}/reviews/{id}/comments` returns id, html_url, path, line (null when outdated). CONFIRMED.
- K4 PENDING check used one page only: CORRECTED to `--paginate`.
- K5 Replies endpoint POST /repos/{o}/{r}/pulls/{n}/comments/{comment_id}/replies: correct; ADDED: comment_id must be the thread's top-level comment (replies to replies are not supported, per REST docs).
- K6 resolveReviewThread(input:{threadId}) correct; optional resolutionReason ADDRESSED|WONT_FIX|INVALID ADDED. Changed `-F id=` to `-f id=` (string, no type coercion).
- K7 Review creation payload: comments[] with path, line, side, start_line, start_side, body: matches REST "Create a review". CONFIRMED.
- K8 PUT pulls/{n}/reviews/{id} with body updates a submitted review's summary; `-F body=@file` reads the file. CONFIRMED.
- K9 `gh event listen` (preview) flags --resource, --event, --timeout (exit 8 on timeout), --count, --follow; events include review.submitted.v1, head.changed.v1, state.changed.v1, check_suite.status.changed.v1, merge_conflict.v1. "Earlier events are not replayed". Watcher: ADDED review.submitted.v1; CORRECTED counting to any human other than us (maintainers, not only the author); bots ignored.
- K10 `/usr/bin/timeout` exists on the macOS test machine (Darwin 27). CONFIRMED.
- K11 `applyTo` values in CTM are single-quoted, comma-separated globs (e.g. trimming-aot: '**/*.cs,**/*.csproj,...'). Playbook hint CORRECTED to say so.
- K12 Workflow outline API (agent/parallel/pipeline/phase, options model/schema/label) matches the real round-1 script that ran.
- K13 `GET repos/{o}/{r}/dependency-graph/compare/{base}...{head}` works read-only on CTM (returns an array; empty for #3475 and for the dotnet-tools bump 825a3880a, so coverage of .NET manifests is partial). ADDED as the dependency-advisory check, with that caveat.
- K14 REST docs re-opened (https://docs.github.com/en/rest/pulls/comments): reply comment_id "must be the ID of a top-level review comment"; multi-line needs start_line + start_side; LEFT = deletions; "Creating content too quickly ... may result in secondary rate limiting". ADDED pacing note.
- C6 follow-up: median time re-checked: chart caption "Median times are 3.8, 3.9, and 12.4 minutes; the 90th-percentile times are 7.3, 7.8, and 20.0". CONFIRMED 12.4. Aggregator: post does not say how many reviewers must raise a finding, nor whether a single-reviewer finding can be dropped. C3 deletion stands.

## Follow-up checks

- Section 7 watcher v2: syntax OK (`zsh -n`), human-count query tested on #3475 (R=11 C=1 since 2026-12-01; Copilot inline comments have user.type Bot, excluded).
- C18 follow-up: "posts nothing on 29% of reviews" is from the 2026-03-05 post, before effort levels existed (Low/Medium previews 2026-06, Lite/Balanced GA 2026-08). Playbook said "(all efforts)": CORRECTED to "(March 2026, before effort levels)".
- C22 follow-up: "Files not reviewed" overview section is SOURCED (2026-11-06) but appears in 0 observed CTM/AABP bodies. Playbook now says "(not seen in CTM)".
- O16 "From repo instructions it enforces only AotSafeAssert and `is { }`" overstated (03 notes: 5/120 comments CITE instruction files, all about those two; #3435 trim findings did not cite a file). CORRECTED to "the only repo instruction rules it cited".
- Section 7: delta step CORRECTED: `git range-diff BASE..LAST BASE..HEAD` is wrong after a rebase onto a new base (old and new base differ). Now `git range-diff LAST...HEAD` (verified against `git range-diff -h`: `<old-tip>...<new-tip>`). ADDED: tag each reviewed head locally (force pushes can drop it from the remote) and, when the author merged the base branch in (as #3475's head 6e455731 does), compare the two PR diffs instead of `git diff LAST..HEAD`.
- Trimmed: merged bullets in sections 1, 3, 6a, 6c, 9 (sources) to hold length.
- Section 3 stage sentence CORRECTED: Max's aggregator does "double-check accuracy"; playbook now says we add a SEPARATE per-finding verify stage (not "a verify stage Max does not describe").
- Final validation: all zsh blocks pass `zsh -n`; the line validator compiles; the updated threads query runs on #3475 (11 threads, new fields present); raw-contents Accept header works.
- Anthropic blog https://claude.com/blog/code-review (2026-03-09) re-opened: parallel find, verify, rank; "It won't approve PRs"; "<1% of findings are marked incorrect". CONFIRMED (sources only).

## Remaining uncertainties
1. Whether Copilot reads replies: docs say no; 2026-09-18 changelog says it honors keep-open replies; community #190754 reports repeats.
2. Whether Max builds or runs tests on a given PR: capability sourced, use not visible in output.
3. Budget-stop semantics: undocumented, seen once (#3344).
4. `resolveReviewThread` `resolutionReason` exists by introspection; not exercised (no writes allowed).
5. `dependency-graph/compare` coverage of .NET manifests: returned empty in both read-only tests.
6. Category shares (~40% reentrancy, etc.): keyword classification by the research agent, approximate.
7. Diversity gain from a Sonnet + Opus second pass is unproven (GitHub's gain was cross-provider).
8. Engineering post: text says +4.9 pts, chart caption 4.70 pts (66.2 vs 61.3).
9. "Max never 🟢": 56 Max rounds observed in two repos; absence is not proof.
10. `gh event listen` is a preview "may not be enabled for your account"; the watcher falls back to polling.
11. Overview "Files not reviewed": sourced, never observed in our sample.

## Final
- PLAYBOOK.md: 451 -> 459 lines (2026-12-04).
