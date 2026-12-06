# Copilot code review: architecture, optimization goals, community evidence (researched 2026-12-04)
Labels: SOURCED (URL), INFERRED (my reasoning). No OBSERVED items (did not read PR 3475 reviews here).

## 1. Architecture and evolution
- SOURCED 2025-10-28: public preview mixes LLM detection + tool calling with deterministic tools (ESLint, CodeQL); findings can be handed to the coding agent for fix PRs. https://github.blog/changelog/2025-10-28-new-public-preview-features-in-copilot-code-review-ai-reviews-that-see-the-full-picture/
- SOURCED 2026-03-05: GA of agentic tool-calling architecture; agent pulls related code, directory structure, references; claims higher quality, less noise, more actionable. Runs on GitHub Actions runners (fallback without runners = limited non-agentic review). https://github.blog/changelog/2026-03-05-copilot-code-review-now-runs-on-an-agentic-architecture/
- SOURCED 2026-09-11: review agent gets full Copilot SDK shell tools (can run builds/tests/scripts) behind firewall; Lite became an ensemble (multiple agents, one review): addressed comments per review +47% high, +31% medium, +11% low, cost -8%; auto-resolution: Copilot resolves its own comments on re-review once a later commit fixes them; still-open feedback stays open. https://blog.github.com/changelog/2026-09-11-auto-resolution-and-analysis-updates-in-copilot-code-review
- SOURCED 2026-11-30 (primary engineering post, Carderera de Diego and Defoin): https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
  - Several independent reviewers per PR, each with fixed prompt/model/tool set; a finding needs only one reviewer. Mixed providers.
  - Two combiners: voting (dedupe via one-shot LLM calls, suppress below vote threshold; cheap; threshold sensitive per PR) and agentic aggregation (reconciles, can read unchanged files to reject a false positive, filters low-severity nits, "double-checks each finding is accurate"; slower and costlier). No separate verification stage described.
  - Rosters (snapshot, may change): Lite 4x GPT-5.6 Luna + voting; Balanced 3x GPT-6.1 Sol + aggregation by GPT-6 Astra; Max 4x GPT-6.1 Sol, 2x Claude Opus 5.5, 2x GPT-6 Astra + aggregation by GPT-6.1 Sol. All tiers share tools and review prompt. Repeated runs of one model show diminishing returns after ~3.
  - Not covered: runtime budget stop, dedupe against earlier reviews (dedupe only across reviewers within one review), comment style. Future idea: "dynamic code review" dispatching persona reviewers to parts of a PR.
- SOURCED 2026-10-28: Max public preview = several independent agents on different providers' models + aggregation agent that reconciles, resolves disagreements, double-checks accuracy. Approvals GA: each review has an approval assessment; pushing new commits dismisses approval. https://blog.github.com/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/
- SOURCED 2026-11-17: Adaptive effort (preview): Copilot picks Lite/Balanced/Max per PR by complexity and risk, capped by configured max; overview comment shows level per run. https://github.blog/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/ ; docs https://docs.github.com/en/copilot/concepts/agents/code-review
- SOURCED docs: effort resolved in order: request-time level, level previously used on the PR, requestor setting, repo, org, enterprise, default Balanced. Context: full repo, cross-repo (public preview, public repos), MCP (GitHub, Playwright default), skills/instructions read from PR head branch, custom instructions, Copilot Memory. Excluded files: some lockfiles, logs, SVG. Model switching unsupported.
- INFERRED: the "runtime budget-stop instruction" in Max reviews is an undocumented per-reviewer time/cost cap; the engineering post mentions cost budget only as a benchmark axis and describes waiting on the slowest reviewer. Not confirmed.
- INFERRED: "previously missed issues" / "resolved since last review" overview sections are not described in any GitHub source I found; the auto-resolution changelog covers resolving only. Secondary claim (gitdash.dev) of open/resolved/previously-missed grouping is unverified.

## 2. What GitHub optimizes for
- SOURCED: signal over noise ("less noise, more actionable", 2026-03-05 changelog); Sept 2026 experiments: "more high-severity findings and fewer nits".
- SOURCED severity rubric (separate grader agent): critical = concrete problem to fix before merging; moderate = affects behavior, unlikely serious harm; low = minor, deferrable. Metrics partly graded by automated agents (vendor-reported). Precision = share real; recall estimated vs issues found by other agents/humans; addressed = fixed at merge; false positive = user marked invalid.
- Comment style: docs say natural-language line comments + applicable suggested changes. SOURCED https://docs.github.com/en/enterprise-cloud@latest/copilot/responsible-use/code-review . The format "title + explanation + failure scenario + fix/test" is NOT documented by GitHub (INFERRED as good practice, matches what actionable means).

## 3. Lite vs Balanced vs Max (GitHub online numbers, 2026-11-30 post)
| | Lite | Balanced | Max |
| Precision | 69% | 75% | 73% |
| Recall (est.) | 57% | 61% | 67% |
| F1 | 62 | 67 | 69 |
| Findings/review | 1.24 | 1.14 | 2.01 |
| High / Med / Low per review | .58/.47/.18 | .41/.65/.08 | .75/1.09/.17 |
| Avg cost (median) | $0.27 ($0.19) | $1.50 ($1.18) | $9.27 ($7.90) |
| Median / p90 time | 3.8/7.3 min | 3.9/7.8 | 12.4/20.0 |
| Critical addressed | 59.9% | 70.0% | 76.3% |
| Moderate addressed | 63.3% | 67.7% | 74.4% |
- Max sample: ~30K internal GitHub/Microsoft reviews (Oct 2-7), different eval set than Lite/Balanced (1.4M PRs) so comparison is loose. ReviewBench: mixing GPT-6.1 Sol + Opus 5.5 = 66.2% critical recall vs 61.3% single family at ~$3/PR. Secondary: https://windowsforum.com/news/github-copilot-code-review-uses-multiple-ai-agents-lite-balanced-and-max-compared.455108/ (notes alert-fatigue risk if Max on every PR).
- INFERRED: Max precision (73%) means roughly 1 in 4 findings is wrong; a reviewer imitating Max should verify each finding and drop weak ones, and expect ~2 findings per PR, not dozens.
- Community failure modes (SOURCED):
  - Re-review loop: discussion #189767 (2026-03-16, ~30 thumbs up, no staff reply): 5 rounds on a 9-file PR with 10,6,4,2,2 new comments, ~3 of 24 useful, severity labels did not separate crashes from wording. Asked to limit re-reviews to verifying prior comments. https://github.com/orgs/community/discussions/189767
  - Repeated rejected suggestions: #190754 (2026-03-27 to 2026-11-18, no staff reply): Copilot re-raises same wrong suggestions despite explanations/resolved threads; docs admit repeats possible. https://github.com/orgs/community/discussions/190754
  - GitHub application card: hallucination (nonexistent problems), misses in large/complex changes. https://docs.github.com/en/enterprise-cloud@latest/copilot/responsible-use/code-review
  - arXiv "Go Home Copilot, You're Drunk" (2026): biggest rejection category false positives/factually wrong (63 cases), hallucinations rare (4), project-specific context invisible to agent. https://arxiv.org/html/2607.21997v2
  - Practitioner guide: most false positives are subjective style/maintainability comments. https://dev.to/rahulxsingh/github-copilot-code-review-complete-guide-2026-255h
- No Reddit/HN threads found.

## 4. Peers
Not researched in depth (not needed). Pattern is consistent with voting/aggregation designs generally.

## Takeaways for a Copilot-Max-style review (INFERRED from sources above)
1. Run several independent passes (different focus/models), dedupe, then an aggregator that re-reads source (incl. unchanged files) to confirm or reject each finding.
2. Report only verified, concrete, severity-labelled findings (critical/moderate/low per rubric above); target ~2 real findings, drop style nits.
3. On re-review: check prior threads first, mark resolved, never re-raise rejected points unless code changed, and cap new exotic findings (known community complaint).
4. Include an approval assessment (ready to merge or not).
5. Run build/tests where possible (agent has shell tools).

## Open questions
- What the "runtime budget-stop instruction" is exactly; no public doc.
- Source of "previously missed issues" and "resolved since last review" sections; only auto-resolution is documented.
- Exact comment template; undocumented.
- Whether Adaptive thresholds and per-reviewer personas exist beyond the "dynamic code review" teaser.
- Model names (GPT-6.x, Opus 5.5) come from one GitHub post; verify if they matter.
- Secondary-only: gitdash.dev, WindowsForum summaries.
