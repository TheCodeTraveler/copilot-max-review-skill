# 04 Review techniques (research notes, started 2026-12-04)
Legend: SOURCED (url) / OBSERVED / INFERRED

## S1 GitHub docs: Using Copilot code review (fetched 2026-12-04, page has no date)
URL: https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review
- SOURCED: each comment has severity High/Medium/Low, with applyable suggested change.
- SOURCED: effort levels Lite (bugs/security/style), Balanced (default; complex logic, security-sensitive, cross-service), Max ("most intensive, multiple high-reasoning models"), Adaptive (preview; picks level up to max). Rough cost/review: ~$0.25 / $1.50 / $10.
- SOURCED: instructions read from PR HEAD branch: .github/copilot-instructions.md, AGENTS.md, .github/instructions/**/*.instructions.md, also CLAUDE.md, GEMINI.md, REVIEW.md.
- SOURCED: Copilot leaves "Comment" reviews (not approvals); no auto re-review unless configured; re-reviews may repeat dismissed comments; human replies are not visible to Copilot.
- SOURCED: tips: describe intentional patterns and high-risk areas; keep instructions focused/scoped; can use agent skills + MCP servers.

## S2 GitHub changelog 2026-03-05 "Copilot code review now runs on an agentic architecture"
URL: https://github.blog/changelog/2026-03-05-copilot-code-review-now-runs-on-an-agentic-architecture/ (2026-03-05)
- SOURCED: agentic tool-calling; gathers related code, directory structure, references on demand. Goals: better findings (correctness, architectural integrity), less noise, actionable guidance. Runs on GitHub Actions.

## S3 GitHub blog "60 million Copilot code reviews and counting" (2026-03+)
URL: https://github.blog/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/
- SOURCED: agent retrieves repo context, explores codebase; catches issues while reading; keeps memory across reviews; makes explicit review plan for long PRs; reads linked issues/PRs to find gaps vs requirements. Agentic switch gave +8.1% positive feedback.
- SOURCED: actionable feedback in 71% of reviews; in 29% it posts nothing; ~5.1 comments/review; "Silence is better than noise." Stronger reasoning model +6% positive feedback, +16% latency.
- SOURCED: quality measured by thumbs up/down and whether flagged issues were resolved before merge. Comments attach to multi-line ranges, related comments clustered.

## S4 GitHub changelog 2026-06-02 "Shape Copilot code review around your team"
URL: https://github.blog/changelog/2026-06-02-shape-copilot-code-review-around-your-team/
- SOURCED: SKILL.md in .github/skills/code-review/ carries team standards; MCP servers (issue trackers, docs, incident tools) feed context; higher effort routes to a higher-reasoning model: fewer false positives, subtler bugs.

## S5 Anthropic code-review plugin (marketplace listing; repo file not retrievable via gh 404 at path)
URL: https://claude.com/plugins/code-review (fetched via search 2026-12-04)
- SOURCED (marketing page): 5 parallel reviewers (CLAUDE.md compliance, bug detection, git history, previous PR comments, code-comment verification); each finding scored 0-100, post only >=80 default.

## S6 Google AutoCommenter
URL: https://arxiv.org/abs/2405.13565 (2024); https://research.google/pubs/ai-assisted-assessment-of-coding-practices-in-industrial-code-review/
- SOURCED: prioritised very high precision; trained on human comments linked to best-practice docs; each finding cites the doc; stale guidance is a maintenance risk (getdx summary https://newsletter.getdx.com/p/ai-assisted-code-reviews-at-google).

## S7 Claude Code docs: ultrareview (/code-review ultra), fetched 2026-12-04
URL: https://code.claude.com/docs/en/ultrareview
- SOURCED: fleet of reviewer agents in cloud sandbox; "every reported finding is independently reproduced and verified"; focus on real bugs, not style. Local /code-review depth "scales with the effort argument" (low..max); 5-15 min; $5-25 per paid review. Can post findings as ONE plain comment.
- INFERRED: the verifier-per-finding design is the key differentiator vs single-pass.

## S8 Anthropic blog "Bringing Code Review to Claude Code" (2026-03-09)
URL: https://claude.com/ja/blog/code-review (en equivalent: claude.com/blog/code-review)
- SOURCED: team of agents search for bugs in parallel; each bug verified to filter false positives; ranked by severity; one overview comment + inline comments; does not approve PRs. <1% of findings marked incorrect by Anthropic engineers; substantive review comments on PRs rose 16% -> 54%; large PRs (>1000 lines) 84% get findings, avg 7.5 issues.

## S9 Anthropic code-review plugin details (secondary; primary file not retrieved)
URL: https://deepwiki.com/anthropics/claude-plugins-official/7.2.4-code-review-plugin (429 on fetch; only search snippet seen)
- SOURCED (secondary snippet, medium confidence): Haiku finds relevant CLAUDE.md files; Sonnet checks CLAUDE.md compliance; Opus does bug detection; each issue independently validated by a fresh subagent; threshold 80.
- NOT VERIFIED: exact false-positive exclusion list. Commonly cited (INFERRED from recollection of the plugin, unverified): skip pre-existing issues, linter/typecheck-catchable issues, pedantic nitpicks, issues on unmodified lines, intentional changes, lines with lint-ignore.

## S10 CodeRabbit "The art and science of context engineering" (2025-07-16)
URL: https://www.coderabbit.ai/blog/the-art-and-science-of-context-engineering
- SOURCED: context = PR metadata, intent from description/linked issues, incremental diff since last review, path filtering of generated files, learnings stored from past feedback, code graph of dependencies. Multi-pass: prep pass gathers, final pass selects context; depth scales with complexity; separate verification layer checks draft comments. Too little context -> hallucination; too much -> dilution (~1:1 code:context).

## S11 Graphite guide on false positives
URL: https://graphite.com/guides/ai-code-review-false-positives
- SOURCED: full-codebase context beats diff-only; favor precision over coverage; developer feedback loop; AI first pass, humans decide architecture. Silent on severity calibration and dedup (so those are INFERRED below).

## S12 Claude Code Code Review service docs (fetched 2026-12-04)
URLs: https://code.claude.com/docs/en/code-review.md ; .../code-review-customize.md ; .../code-review-pull-requests.md ; .../code-review-local
- SOURCED: 4 stages: Find (several agents in parallel on diff + surrounding code) -> Verify (check candidates against code, drop false positives) -> Rank (dedupe, severity) -> Post (inline comments + summary + check run). Reads diff + surrounding code, does not build/run. Does not approve/block. Default focus: correctness, "bugs that would break production".
- SOURCED: levels Quick/Standard/Deep. Local /code-review: "At low, reports findings it is most confident in (fewer false positives). From medium through max, broadens coverage." Cap 32 findings via ReportFindings. Honors CLAUDE.md, not REVIEW.md locally.
- SOURCED severity: Important (bug to fix before merge), Nit (minor), Pre-existing (bug present before the PR).
- SOURCED REVIEW.md techniques: redefine what "Important" means; cap nits ("at most five"); "Do not report" list (CI-enforced lint/format/type errors, generated, lockfiles); "Always check" rules (new routes have integration test, no PII in logs, tenant-scoped queries); require evidence: "behavior claims need a file:line citation in the source, not an inference from naming"; higher bar for low-value paths ("only report if near-certain and severe"); finders AND verifiers both receive REVIEW.md; final write-up step consults it before settling severity.
- SOURCED re-review: later review "focuses on what changed since last review and posts fewer nits and pre-existing findings"; reads replies on earlier findings and may resolve the thread or post ONE follow-up reply; resolves its own threads when it judges the issue fixed; identical-diff pushes keep earlier result; the review states how many findings it left out as "outside the scope of this re-review"; recurring false finding -> add rule to REVIEW.md.
- SOURCED: instruction file read from base/default branch, never from PR head (anti-injection). (Contrast: Copilot reads PR head.)

## S13 Google eng-practices
URLs: https://google.github.io/eng-practices/review/reviewer/looking-for.html ; .../comments.html
- SOURCED checklist: design; functionality (edge cases, concurrency); complexity/over-engineering; tests ("Will the tests actually fail when the code is broken?"); naming; comments explain WHY; style (prefix "Nit:"); consistency; docs updated when behavior changes; look at every line; context beyond diff; praise good things.
- SOURCED comment style: about the code not the developer; explain why; author owns the fix; label severity Nit:/Optional:/FYI: so not everything is mandatory.

## S14 Google "Resolving code review comments with ML" (2023-05-23; ICSE-SEIP 2024)
URL: https://research.google/blog/resolving-code-review-comments-with-ml/
- SOURCED: author effort grows ~linearly with comment count; suggested edits often not applicable due to author's concurrent changes. INFERRED: fewer, higher-value, concrete-fix comments reduce author cost; re-anchor suggestions against current head each round.

## S15 Microsoft AI code review at scale (2025-07-14)
URL: https://devblogs.microsoft.com/engineering-at-microsoft/enhancing-code-quality-at-scale-with-ai-powered-code-reviews/ (from search snippet only; body not fetched)
- SOURCED (snippet): >90% of internal PRs, 600K+/month; human-in-the-loop "apply change"; feedback loops needed.

## S16 Microsoft blog (fetched body, 2025-07-14)
URL: https://devblogs.microsoft.com/engineering-at-microsoft/enhancing-code-quality-at-scale-with-ai-powered-code-reviews/
- SOURCED: each comment carries a category (exception handling, null check, sensitive data); suggested fixes need explicit author accept; repo-specific guidelines + custom prompts (e.g. check regressions vs historical crash patterns); no precision numbers published.

## S17 GitHub docs: Copilot code review concepts (fetched 2026-12-04)
URL: https://docs.github.com/en/copilot/concepts/agents/code-review
- SOURCED: Max = "multiple high-reasoning models for the most intensive review"; ~$10 avg ($1.50-$25). Instructions read from head branch. Skips lock/log/SVG files. Reviews once unless re-requested. Not guaranteed to find all problems; "validate carefully". Instructions are short natural-language statements; longer ones raise consumption.

## S18 Adversarial Review (arXiv 2608.18167, 2026-08-16, ICML DL4C workshop)
URL: https://arxiv.org/abs/2608.18167
- SOURCED: 3 agents (main, reviewer, critic); critic audits reviewer BEFORE edits; naive version suffered "false consensus" (agents agreeing without evidence); adding explicit, evidence-grounded disagreement gave best F1 on SWE-PRBench. Takeaway: verifiers must be instructed to try to REFUTE, with evidence, not confirm.

## O1 OBSERVED: Copilot output format on CTM (PR 3474 reviews, read via gh api)
URL: https://github.com/CommunityToolkit/Maui/pull/3474
- OBSERVED: review body = state line ("Changes recommended" / "Needs a closer look"), one-sentence summary, "N open issues" list with severity icon (High/Medium) + titled links to inline threads, "previously missed issues ... in code that hasn't changed since last review" section across rounds. Inline comment = 2-3 sentences: mechanism ("Player.Stop() synchronously raises StateChanged(Stopped), whose handler can disconnect and dispose the player") -> consequence (SeekTo(0) throws on disposed player) -> fix + test ("Guard post-stop work against disposal and add regression test that disconnects from Stopped handler"). Reentrancy/lifecycle bugs dominate its findings in this repo.
- OBSERVED: an inline comment cites the exact file path+line, and stays about the code.

## Tools that did NOT yield primary sources (gaps)
- anthropics/claude-code plugins/code-review/commands/code-review.md: 404 via gh and raw (path moved/renamed to bundled /code-review skill). Exact prompt text and the exact false-positive list are NOT verified.
- Meta review tooling, Greptile/Graphite internal pipeline docs: only vendor marketing summaries via search; not deep-read.

# Concrete checklists (INFERRED synthesis from S12, S13, O1 and CTM AGENTS.md; mark each as the finder prompt for a stage)
1. Correctness / state machines: enumerate states and transitions touched; for each event, who raises it, synchronously or async, on what thread; what state is visible when handlers run; ordering changes (reordered statements!) -> what ran before that callback that no longer does; initial/terminal states; idempotence of Stop/Dispose/Play twice; off-by-one, null, default values.
2. Concurrency / callback reentrancy: any call that synchronously raises an event or invokes user code (handlers can disconnect, dispose, start new operations, re-enter); locks held across callbacks; TaskCompletionSource completion on all paths (success, cancel, exception, replaced source); fire-and-forget exceptions; UI-thread affinity; races between a replaced operation and its old completion.
3. Resource lifecycle / disposal: every Subscribe has Unsubscribe; handler Disconnect cleans native listeners; use-after-dispose guards after any callback; Dispose idempotent; CTS/Timer/Player/Surface released on every exit incl. exceptions; handler lifecycle (CreatePlatformView once per handler); leaks via strong refs on mobile.
4. Error handling: exceptions swallowed or turned into silent success; failure paths that leave state half-updated; finally-cleanup; error surfaced to MediaFailed/event vs thrown; argument validation at the call.
5. API / behavior / breaking changes: public signature or default behavior change vs latest release (CTM: align with v17.0.0); event ordering/count changes; obsoletion path; [SupportedOSPlatform]; docs + release-note breaking-change entry.
6. Test adequacy: does each new test FAIL without the fix (revert the fix mentally or actually, run it)? asserts on the observable bug, not just no-throw; deterministic (no sleeps/races); covers the reentrant/dispose path; unit AND device tests per CTM rule; Turkish culture where strings/numbers; flaky-prone patterns.
7. Docs/samples: XML docs accurate, Sample demo for changed features, docs PR needed.
8. Security: input validation, URL/path handling, secrets/PII in logs, injection, permissions.
9. Performance: allocations on hot paths, sync-over-async, blocking UI thread, repeated native calls, event storms.
10. Platform specifics: per-platform (Android/iOS/Catalyst/Windows/Tizen) semantic differences, API-level guards, #if consistency, behavior parity across platforms, trim/AOT safety (CTM IL warnings as errors).
11. Repo rules (CTM AGENTS.md): naming (Try pattern, verbs), no `is { }`, comments only WHY, no jargon, trimming/AOT, culture.

# Comment phrasing (SOURCED S13, S12, O1; INFERRED where marked)
- One issue per comment, anchored to file:line (SOURCED S12 "file:line citation").
- Template: severity tag -> mechanism (what runs, in what order) -> concrete failure scenario (inputs/state -> wrong result) -> evidence (code permalink / test that shows it) -> proposed fix (diff or sentence) -> test suggestion -> link to repo rule if one applies. (INFERRED from O1 + S13)
- Talk about the code, not the author; explain why; thank and credit what is good (S13; every posted comment also starts with an AI-disclosure opener, see SKILL.md).
- Label Nit/Optional/FYI so only blocking items block (S13). Cap nits (S12).
- Offer a suggestion block only when the fix is mechanical and anchored to current head (S14 insight: stale suggestions fail).

# Re-review loop and convergence (SOURCED S12/S3/O1 + INFERRED)
- Later rounds focus on CHANGED code since last round; report older unchanged-code findings once, labelled "previously missed" (O1, S12).
- Read author replies on each thread; resolve when fixed, one follow-up reply max if not (S12).
- Track a ledger of findings: id, file:line, severity, status (open/fixed/disputed/withdrawn); dedupe against ledger so repeats are not re-posted (INFERRED; S3 "memory across reviews").
- Convergence rules (INFERRED, consistent with the skill's "realistic scenarios only" rule): after round 2, new findings must be (a) introduced by the new commits or (b) high severity with a realistic app-developer trigger; exotic edge cases where several handlers write the same state are Nit/FYI, never blocking; blocking = Important only. Approve when no open Important and every disputed item has an evidence-backed reply. Silence is better than noise (S3).

# Recommended pipeline for a Claude Max-equivalent review
Design goal: match Copilot Max (multiple high-reasoning models, agentic repo exploration, plan, memory) and exceed it with Anthropic's find -> verify -> rank -> post and Adversarial-Review ideas. Model roles as first drafted: a judgment model (Opus) for judgment, verification and synthesis; a checklist model (Sonnet) for finders that read code; a command runner (Haiku) for commands (gh fetches, builds, test runs, polling). SKILL.md later moved the judgment finders to the judgment model (05-factcheck M1).

Stage 0 Context gathering (Haiku fetch + Opus synthesis) [S3 linked issues, S10 PR metadata/incremental diff/path filter/code graph, S7 PR mode]
 - gh pr view/diff, base vs head, commits, linked issues + PR description, existing review threads (all reviewers, GraphQL), CI status, changed-file list; filter lock/generated/vendor files (S17, S12).
 - Check out head in a persistent worktree/archive snapshot; read FULL changed files not just hunks, callers/callees, event raisers, similar code on other platforms, tests touching the area, git log/blame of touched lines (S5 git-history agent), prior PRs/comments on same files (S5).
 - Read repo rules: AGENTS.md, CLAUDE.md, .github/instructions/*.md, CONTRIBUTING (S1, S12 "link to repo rules").
 - Opus writes a review plan: intent of PR, risk map, per-dimension focus (S3 "explicit review plan for long PRs").
Stage 1 Dimension finders (parallel Sonnet, or Opus for lifecycle/concurrency) [S5 five parallel reviewers, S12 Find, S17 Max multiple models]
 - One agent per checklist above (correctness/state machine, reentrancy/concurrency, lifecycle/disposal, error handling, API/breaking/docs, tests-fail-without-fix, platform/trim/AOT/culture, repo-rules, security/perf as relevant). Each outputs candidate findings in a fixed schema: file:line, claim, trigger scenario, evidence quoted from source, proposed fix, self-confidence.
 - For tests: actually run the new tests against the base (without the fix) when feasible via Haiku command runner (S13 "tests fail when code is broken").
 - Use two different models on the highest-risk dimension and union results (S17 Max = multiple models; INFERRED benefit).
Stage 2 Adversarial verification (fresh Opus per finding, no finder context) [S12 Verify, S7 independent reproduce, S18 critic, S5 per-issue validation, S10]
 - Verifier gets only the claim + repo, is told to REFUTE with evidence (trace the code path, check guards, check whether callers/tests already cover, check it is introduced by this PR vs pre-existing). Must cite file:line; no inference from names (S12 REVIEW.md tip). Where possible reproduce with a small test/run (Haiku runs).
 - Outcomes: CONFIRMED / PLAUSIBLE / REFUTED. Drop REFUTED; drop findings that CI/linters enforce, pre-existing (unless labelled), speculative, or exotic (S12 do-not-report list).
 - Guard against false consensus (S18): verifier prompt demands a stated best counter-argument before its verdict.
Stage 3 Severity calibration + dedup (Opus) [S12 Rank, S3, S14]
 - Merge duplicates across finders; assign Important/Nit/Pre-existing (S12) or High/Medium/Low (S1/O1); Important only for bugs that break behavior a realistic app developer hits; cap nits (~5); order by severity; keep total small (Copilot ~5 per review, S3; Google: author effort ~ comment count, S14).
 - Compare with ledger of earlier rounds + other reviewers' threads (including Copilot's) and drop repeats.
Stage 4 Write-up (Opus) [S13 comments, S12, O1]
 - One inline comment per finding: severity, mechanism, concrete failure scenario, evidence permalink, proposed fix, suggested test, repo-rule link; kind tone, credit what is good. Summary body: verdict state, N open issues, what was checked and found clean (so silence is informative), what was out of scope.
 - Start with the AI-disclosure opener, stay concise, and post only with the maintainer's go-ahead.
Stage 5 Re-review loop (Opus, cheap Haiku watcher for waiting) [S12 later review, S3 memory, O1 previously missed]
 - Haiku watches for new pushes/replies (gh event listen or poll < 5 min sleeps, writing results to persistent notes).
 - Fresh Opus agent: diff since last reviewed commit; re-verify each open finding is fixed (read the code, run test), resolve or reply to threads; read author replies and respond with evidence; run Stages 1-3 only on new commits plus any still-open items; new findings in unchanged code are posted once as "previously missed" with a high bar.
 - Convergence: round >= 3 only blocking Importants; approve when none open. Update the ledger and the resume file after every step (save as you go).
Quality knobs (SOURCED S12): maintain a REVIEW-style rule list for the repo (what Important means, do-not-report list, always-check list, nit cap, evidence requirement). Feedback loop: when the author disputes a class of finding correctly, record it in the ledger/rules so it is not repeated (S10 learnings).
Cost reference: Copilot Max ~$10 avg (S17); Anthropic ultrareview $5-25, 5-15 min (S7).
