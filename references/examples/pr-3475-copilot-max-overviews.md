# PR #3475  https://github.com/CommunityToolkit/Maui/pull/3475

The six Max (adaptive) overview bodies Copilot posted on this public PR, verbatim, oldest first. Each header line gives the review ID, the reviewed commit and the time (UTC).

===== 6175641953 b0c18a8e32 2026-12-03T18:07:41Z
<!-- ccr-overview-v2 -->

### 🟡 Changes recommended

Source changes during state or position notifications can trigger MediaOpened for an unready or cleared source and suppress the replacement’s actual open event.

<details open>
<summary><strong>4 open issues</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Ignore stale READY callbacks after a source replacement](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219472) · New
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Stop raising MediaOpened if property handlers replace the source](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219600) · New
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Test retrying the same source after a failure](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219708) · New
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Test that artwork loading blocks the previous media from opening](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219797) · New
</details>

<sub>Review effort: Max (adaptive)</sub>
===== 6177608390 e025be9d56 2026-12-03T20:08:32Z
<!-- ccr-overview-v2 -->

### 🟡 Changes recommended

The new PlaybackState access can reach a disposed player after a SeekCompleted handler disconnects the view, potentially terminating the app without an active source-token guard.

<details open>
<summary><strong>2 open issues</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Require an active source token before accessing the player](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4790769353) · New
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Use AotSafeAssert for nullable equality](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4790769443) · New
</details>

<details>
<summary><strong>4 resolved since last review</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Stop raising MediaOpened if property handlers replace the source](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219600)
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Ignore stale READY callbacks after a source replacement](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219472)
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Test that artwork loading blocks the previous media from opening](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219797)
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Test retrying the same source after a failure](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219708)
</details>

<sub>Review effort: Max (adaptive)</sub>
===== 6179320093 27aee32e44 2026-12-03T21:58:01Z
<!-- ccr-overview-v2 -->

### 🔵 Needs a closer look

A seek started during loading can cause MediaOpened to incorrectly report Playing after the seek completion handler pauses the player, because stale playback state is restored.

**No open issues** 🎉

<details>
<summary><strong>1 previously missed issue</strong></summary>

In code that hasn't changed since last review

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> Reconcile playback state after completing a pending seek</summary>

`src/​CommunityToolkit.Maui.MediaElement/​Views/​MediaManager.android.cs:254`

If a seek was started while loading, its `SeekCompleted` handler runs before this call and can pause the player. `OnPlaybackStateChanged` has already captured the old Playing state and restores it after the handler, so `MediaOpened` reports Playing even though the ready player is paused. Reconcile the state with the player after completing the seek, before raising the event, while retaining the source/disposal guards.
</details>
</details>

<details>
<summary><strong>2 resolved since last review</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Require an active source token before accessing the player](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4790769353)
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Use AotSafeAssert for nullable equality](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4790769443)
</details>

<sub>Review effort: Max (adaptive)</sub>
===== 6180675424 5b58bf1c7b 2026-12-03T23:46:18Z
<!-- ccr-overview-v2 -->

### 🟡 Changes recommended

A StateChanged handler can stop the player, yet MediaOpened still fires without rechecking readiness, causing the pending open to be lost.

<details open>
<summary><strong>1 open issue</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Keep pending open when a state-change handler stops playback](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4793202597) · New
</details>

<sub>Review effort: Max (adaptive)</sub>
===== 6184282882 c6736d67c1 2026-12-04T06:11:07Z
<!-- ccr-overview-v2 -->

### 🟡 Changes recommended

Reentrant Android callbacks can fire MediaOpened with stale or idle playback state, while direct Play()/SeekTo() calls from the event remain untested.

<details open>
<summary><strong>3 open issues</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Defer MediaOpened when PlayWhenReady changes during SeekCompleted](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130642) · New
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Test Play and Seek reentrancy from MediaOpened](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130708) · New
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Recheck readiness after MediaOpened property notifications](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130760) · New
</details>

<details>
<summary><strong>1 resolved since last review</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Keep pending open when a state-change handler stops playback](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4793202597)
</details>

<sub>Review effort: Max (adaptive)</sub>
===== 6192072926 f4cce50161 2026-12-04T15:52:25Z
<!-- ccr-overview-v2 -->

### 🟡 Changes recommended

A critical Android stop/retry bug leaves the deferred-open flag set, allowing a seek to be reported as complete while it is still buffering.

<details open>
<summary><strong>1 open issue</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/high-v2-light.png" alt="High severity" width="62" height="18" align="texttop"></picture> [Clear deferred-play state on non-ready transitions](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4802153518) · New
</details>

<details>
<summary><strong>3 resolved since last review</strong></summary>

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Recheck readiness after MediaOpened property notifications](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130760)
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Test Play and Seek reentrancy from MediaOpened](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130708)
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.svg"><img src="https://github.githubassets.com/static/images/icons/copilot-code-review/medium-v2-light.png" alt="Medium severity" width="62" height="18" align="texttop"></picture> [Defer MediaOpened when PlayWhenReady changes during SeekCompleted](https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130642)
</details>

<sub>Review effort: Max (adaptive)</sub>
