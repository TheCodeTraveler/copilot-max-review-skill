# 03 Empirical analysis of real Copilot reviews (CTM + AABP), mined 2026-12-04

CTM = CommunityToolkit/Maui, AABP = TheCodeTraveler/AsyncAwaitBestPractices; both public. Counts are from one research pass on that date.

Method (OBSERVED): `gh api` REST (`pulls/{n}/reviews`, `pulls/{n}/comments`) + GraphQL `reviewThreads` for all PRs created since 2026-09-01 in CommunityToolkit/Maui (130 PRs) and TheCodeTraveler/AsyncAwaitBestPractices (34 PRs). Author = `copilot-pull-request-reviewer[bot]`. Per-PR verbatim dumps of Copilot's output: `examples/pr-<n>.md` (PRs 3311 3331 3344 3367 3433 3435 3441 3461 3465 3466 3467 3472 3473 3474 3476 3477 3481 3484; #3475's six overviews: `examples/pr-3475-copilot-max-overviews.md`). Verbatim quotes: `examples/verbatim-inline-quotes.md`. The raw JSON and the mining scripts are not included. All PR numbers below are in CommunityToolkit/Maui unless marked AABP.
Claim tags: OBSERVED = seen in the data; INFERRED = my reasoning.

## 0. Coverage
OBSERVED: Copilot reviews exist on 44 CTM PRs and 3 AABP PRs since Sept. Effort strings in footer (`Review effort: X`): Max, Max (adaptive), Balanced, Balanced (adaptive), Lite, Lite (adaptive). Max PRs with inline findings: #3311 #3367 #3433 #3435 #3441 #3461 #3465 #3466 (12 Max rounds) #3467 (5) #3472 (8 Max(adaptive)) #3474 #3475 (6) #3476 #3477 #3484. Total 120 Max/Max(adaptive) inline comments collected; 150 Copilot threads on 16 Max-related PRs.
Format history (OBSERVED): Oct 2026 (#3344 early, #3331, AABP) bodies use `## Copilot review overview` + `**Review tier:**`/`**Review effort:**` + `**Findings:** None` + tables ("Issues resolved since last review" table). The `<sub>Review effort: ...</sub>` footer + `<details open>` list is the current v2 layout (from ~Nov; "(adaptive)" suffix appears from 12/03). Oldest format (#3309, Oct): `### 🟢 Approval recommended` + "Pull request overview" + "File summaries" + "Review details: Files reviewed 1/1, Comments generated 0".

## 1. Overview comment skeleton (current, OBSERVED)
```
<!-- ccr-overview-v2 -->

### <emoji> <verdict label>

<ONE sentence: the headline risk, written as a defect statement or, for 🔵, the human-judgement area>

<details open>
<summary><strong>N open issues</strong></summary>      (singular "1 open issue"; older: "N open findings")

- <picture>severity badge (high-v2|medium-v2|low-v2 svg; alt="High severity" etc., width=62 height=18)</picture> [Imperative title of fix](…/pull/N#discussion_r<id>) · New
</details>
-- or when none --  **No open issues** 🎉

<details><summary><strong>N resolved since last review</strong></summary>
- <badge> [title](discussion link)       (no "· New")
</details>

<details><summary><strong>N previously missed issue(s)</strong></summary>
In code that hasn't changed since last review
<details><summary><badge> Title</summary>

`path/​with/​zero-width/​spaces.cs:254`        (file:line in backticks)

Body paragraph (same style as an inline comment)
</details></details>

<sub>Review effort: Max (adaptive)</sub>
```
- FIRST review of a PR adds (OBSERVED #3466, #3344, #3481): `<details><summary><strong>What changed in this PR</strong></summary>` with a 1-2 sentence description, `**Changes:**` 3 bullets, and a `| File | Description |` table with zero-width spaces in paths. Later Max rounds omit it (OBSERVED in 3475/3466 rounds 2+).
- Issue titles are imperative fix-oriented ("Ignore stale READY callbacks after a source replacement", "Test retrying the same source after a failure", "Use AotSafeAssert for nullable equality") or symptom statements ("Disabled state does not disable Windows segments"). Inline comments in the same review are listed in the overview in the same order, `discussion_r` ids sequential.
- Severity badges: High, Medium, Low only (OBSERVED counts across all overviews incl. repeated resolved lists: Medium 285, High 157, Low 69; no "Critical" badge ever). Max rounds mostly Medium; High is for crash/data-loss/wrong-state/build-break (e.g. sample startup KeyNotFound, CsWinRT1028 build break, stale callback consumes pending-open flag).
- The one-sentence summary can say "A critical Android stop/retry bug ..." (OBSERVED 3475 round 6) even though badge is High; no separate "critical" badge.

### Verdict labels (OBSERVED, count x effort across all reviews)
- 🟡 Changes recommended: any OPEN issue. Max 21 + Max(adaptive) 15; also Balanced 15, Lite 2-3. Every Max round with open issues = 🟡, including a single Medium test-gap issue.
- 🔵 Needs a closer look: NO open issues but Copilot still wants human judgement/static-review caveat. Appears after the last finding is resolved ("No open issues 🎉" + 🔵 + summary naming residual risk e.g. "Reentrant selection changes ... require human assessment"). Also appears on a "previously missed issue" only round (🔵 with 1 previously-missed, #3475 round 3, #3472 round 2) and on Lite reviews of dependency bumps ("static review cannot verify package binding", #3481).
- 🟢 Approval recommended: 17 occurrences, ONLY Balanced / Lite / old-format (none) reviews, never Max/Max(adaptive). INFERRED: Max reviews do not converge to green; their terminal state is 🔵 (observed final state of #3466, #3467, #3472, #3475 pending).
- 🔴: never observed (0 of ~140 labelled reviews). Do not assume it exists.
- So the "approve" signal from Copilot Max = 🔵 + "No open issues 🎉"; an approving human review is separate.

## 2. Inline comment anatomy (OBSERVED, 120 Max comments)
- Length: min 216, median 378, max 733 chars. Almost always ONE paragraph of 2-4 sentences. No headings, no bullet lists, no emoji, no severity text inside (badge is only in the overview).
- No ```suggestion blocks at all in the 120 Max comments (0/120). Fix is proposed in prose as the last sentence, imperative ("Check `Player.PlaybackState` before clearing the flag", "Mark both this declaration and `Popover<T>` at line 260 as `partial`, matching the existing `Popup` types").
- Opening sentence patterns: (a) conditional trigger: "When a `StateChanged` handler replaces `Source` ...", "If ...", "With mask `XX")`, backspace ..."; (b) "Please add/use ..." for tests and repo rules (about 25/120 are test-coverage requests, ~21%); (c) declarative mismatch ("The PR description says ...", "`IsEnabled=False` leaves ...").
- Structure: trigger/precondition -> concrete wrong outcome (often with literal inputs: `window (0,0,400,500), anchor (150,650,100,40)` -> bounds `(100,550,200,100)`; `[Day, Week]` + `Insert(0,"Hour")` -> focus restored to Day) -> required fix, sometimes naming the test to add ("add a test that replaces the source from that handler").
- Cites repo rules by path:line: `.github/instructions/trimming-aot.instructions.md:107` (AotSafeAssert for value-type collection assertions in device tests), `src/CommunityToolkit.Maui.DeviceTests.Shared/AotSafeAssert.cs`, `.github/instructions/codestyle.instructions.md` (empty property pattern `is { }` -> explicit type pattern). 5/120 reference repo instruction files, all about AotSafeAssert / `is { }`.
- Cites upstream source with permalinks at full SHAs (12/120 link github.com/dotnet/maui; e.g. MAUI queues nested property writes; WeakEventManager keeps a weak ref to target).
- Flags PR-description inaccuracies too (#3472: "The PR description says a destroyed activity's layout is never removed, but this code always removes it...").
- Compile-level claims are made from static reading (CS0104 ambiguity, CS0419 cref, xUnit obsolete-as-error overload, CsWinRT1028) - OBSERVED to be specific and verifiable.

### 8 verbatim representative comments
See `examples/verbatim-inline-quotes.md` (PR #3475 stale READY callback; #3475 test request; #3466 AotSafeAssert.All; #3472 `is { }`; #3441 maskedText; #3465 CsWinRT partial; #3472 PR description mismatch; #3467 sample startup crash). Short ones in full:
1. #3466: "Please use `AotSafeAssert.All` for all four `bool[]` checks in this test. `.github/instructions/trimming-aot.instructions.md:107` requires this helper for value-type collection assertions in device tests so they stay on the supported NativeAOT-safe assertion path."
2. #3472: "Use an explicit `MediaElementHostActivity` type pattern instead of the empty property pattern here. This preserves the null check while making the bound value's type visible, consistent with the nullability guidance in `.github/instructions/codestyle.instructions.md`."
3. #3465: "Without `partial`, CsWinRT cannot generate the inherited WinRT interface implementations for this `ContentView` subclass, causing CsWinRT1028 to fail the Windows build. Mark both this declaration and `Popover<T>` at line 260 as `partial`, matching the existing `Popup` types."
4. #3475: "Please add Android device tests that call `Play()` and `SeekTo()` directly from `MediaOpened` and verify playback and seek completion. The new tests invoke those operations only after polling for the event, so they do not exercise the reentrant ExoPlayer callback path that this change introduces for those consumers."

## 3. Defect taxonomy (INFERRED classification by keyword + reading of first 230 chars of 114 Max comments; first-match, so counts are approximate)
| Category | ~Count | Typical severity | Examples |
|---|---|---|---|
| Reentrancy / callback ordering / stale state / queued notifications | ~45 | Medium-High | #3475 (all 11 are this), #3466 SegmentedControl collection-notifier + MAUI queued property writes (~20), #3472 window-detach listener snapshots |
| Test gaps / weak assertions (test passes anyway, doesn't cover new path, AotSafeAssert) | ~14 (+ more embedded) | Medium | #3475 retry-after-failure, #3472 fullscreen dispose, #3466 disabled-state assertion always false |
| Platform behavior / UI (RTL FlowDirection, focus, color, clipping, audio ducking) | ~12 | Medium | #3467, #3465 popover placement, #3484 audio session |
| Races / cancellation / async | ~8 | Medium-High | #3311 Started/stop semaphore, token not passed through export, #3465 hide vs window destroy |
| Build / compile break | ~7 | High | CsWinRT1028, CS0104, CS0419 cref, xUnit overload, missing using |
| Lifecycle / disposal / leaks | ~6 (more overlap with reentrancy) | Medium-High | iOS retain cycle (#3466), Disconnect leaves dialog open (#3467), WeakEventManager capturing lambda |
| Startup crash / unhandled exception | ~4 | High | Sample `AppShell.viewModelMappings` missing mapping -> KeyNotFoundException (#3465, #3467) |
| Accessibility (TalkBack/Narrator/SemanticProperties overwritten, no accessible name) | ~4 | Medium | #3467, #3484 picker name |
| Trimming/AOT | ~4-5 | Medium-High | #3435 (guard bypass, DynamicDependency), AotSafeAssert findings in 4 PRs |
| Docs / PR description mismatch | 2 | Low-Medium | #3472 |
| Style/repo rules (`is { }`) | 1 | Low | #3472 |
| Culture | 0 | - | NO culture finding in any Max review; #3441 masked-behavior input logic had none. INFERRED: Copilot Max does not hunt Turkish/culture issues unless the code obviously uses culture APIs |
| Naming | 0 | - | none |
| Performance | 0 | - | none |
Severity (counting badges in current overviews, includes repeats): Medium 285, High 157, Low 69.

## 4. Outcomes (OBSERVED via GraphQL threads + replies; 150 Copilot-started threads, 16 PRs)
- Resolved 122/150 (the 28 unresolved are on PRs not yet reviewed/merged: #3441 3, #3461 8, #3465 16 - zero author replies there, they are open drafts/PRs without author iteration; #3476 1).
- Author replied in 92; of those: ~83 "fixed/added/done" style, 1 explicit disagreement (#3475: "I disagree that this happens in practice ... both ready callbacks come from one ExoPlayer flush" - still added the guard), ~8 "No change needed" / "No longer applies" (e.g. #3484 InterruptWhenAudible design change, #3344 replies "No change needed: GetNativeOpacity runs only inside AttachAndRun ..."), and 1 declined with reasoning (#3466 kept WeakEventManager "to stay consistent with the Toolkit", then explained why a capturing handler is not collected).
- So acceptance is high (~90% fixed) but many fixes were applied even where the author thought the scenario exotic. Rejections that were accepted by Copilot: Copilot's next review marks them "resolved since last review" without argument.
- Escalation across re-review rounds (OBSERVED):
  - #3466: 12 Max rounds in 14.5 h (12/01 09:52 -> 12/02 00:34). Round open counts: 6,5,8,4,1,1,2,7,2,0,1,0. Round 1 findings were practical (compile errors, retain cycle, Windows disabled state, selection semantics). From round 3 onward findings become multi-step reentrancy scenarios with two shared controls, a TwoWay-bound index, MAUI's queued nested property writes, `Move(0,1)` over duplicate labels, Reset/Clear/Add batches, detach+reattach inside SelectionChanged. Each fix opened new findings in the new reentrancy code (rounds 8, 11).
  - #3475: 6 rounds in 22 h: 4 -> 2 -> 0 (+1 previously missed) -> 1 -> 3 -> 1. Findings progress: stale READY after source replace -> handler replaces Source during property notifications -> SeekCompleted handler disconnects view -> StateChanged handler calls Stop() -> Play() from Paused handler -> Duration handler calls Play + queued Playing handler Stop -> (round 6, High) stop/retry leaves deferred-open flag set. Each round's finding is a handler-reentrancy permutation of the previous fix.
  - #3472: 8 rounds, Medium/Low findings after round 5 narrow to test-coverage and one-liner nits; final 🔵 after 3 resolved.
  - #3467: 5 rounds: 13 -> 2 -> 1 -> 0 -> 0, converged fast (practical findings: crash on startup, a11y, alpha handling).
  - #3465: single Max round, 16 findings (7 High / 9 Medium), no iteration yet.
  - #3484: round 1 6 open, round 2 9 open (design pivot: findings against code the previous round introduced; author reported "No longer applies" for 3 after redesign).
- Pattern (INFERRED): Max finds additional, increasingly exotic, same-theme defects each round when the fix adds reentrancy/guard logic; convergence only when author stops adding guards or when a finding class (tests, build) is exhausted. The skill's realistic-scenarios rule (no escalation into exotic setups where several handlers write the same state) applies: a reviewer imitating Max should stop after the second-order pass.
- "Previously missed issue(s)" (OBSERVED 4 reviews in #3466, #3467, #3472x? and #3475): appears when a re-review finds a defect in code that did not change; shown inside the overview only (no inline thread), under 🟡 or 🔵.

## 5. Budget / quota / failure messages (OBSERVED verbatim)
- "Copilot was unable to review this pull request because the user who requested the review has insufficient remaining quota. Try requesting a review at a lower effort level." (current; #3473 12/03 16:20Z; 33 occurrences)
- "Copilot was unable to review this pull request because the user who requested the review has reached their quota limit." (older, #3331 10/04)
- "Copilot wasn't able to review any files in this pull request. Check if the **Files changed** in this pull request are included in [default exclusions](https://docs.github.com/en/copilot/reference/review-excluded-files)." (AABP #337)
- Degraded review: `> [!NOTE]\n> Copilot was unable to run its full agentic suite in this review.` followed by overview + "**No open issues** 🎉" and `Review effort: Lite` (#3331 11/08). INFERRED: Lite results are not a verdict to rely on; a quota-limited review silently drops to Lite.
- Quota failure reviews have state COMMENTED, no overview marker, no inline comments.

## 6. Other observations useful for emulating Max
- Max reviews target the head commit; each push gets a new review (commit_id differs); counts "resolved since last review" by matching thread titles.
- Max/Max(adaptive) vs Balanced on the same PR (#3344: Balanced x21, Max x5; inline findings from Balanced are shorter 154-264 chars, Max 216-733): Max comments are longer, more scenario-driven, link upstream source.
- "Max (adaptive)" footer only on 12/03-12/04 reviews; "Max" on 12/01-12/02 and earlier. INFERRED: same depth, adaptive picks depth per PR (also yields Lite (adaptive) on trivial PRs: #3481, #3482).
- Copilot's repo-rule coverage is narrow: it enforces AotSafeAssert and `is { }` (from .github/instructions) but nothing about naming or comments (0 findings), and no culture checks.
- Copilot Max always asks for a regression test when the fix introduces a new path (about 1 in 5 findings).
