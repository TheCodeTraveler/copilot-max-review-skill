# Verbatim Max inline comments

Eight representative Copilot Max inline comments from public CommunityToolkit/Maui pull requests, verbatim, each with its link.

**PR #3475** `src/CommunityToolkit.Maui.MediaElement/Views/MediaManager.android.cs:246` (https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4789219472)

When a `StateChanged` handler replaces `Source` on the first Paused/Playing notification, the old item's queued READY callback consumes the replacement's pending-open flag. This raises `MediaOpened` while the replacement is still buffering and suppresses its real open event. Check `Player.PlaybackState` before clearing the flag, and add a test that replaces the source from that handler.

---
**PR #3475** `src/CommunityToolkit.Maui.MediaElement/Views/MediaManager.android.cs:271` (https://github.com/CommunityToolkit/Maui/pull/3475#discussion_r4796130708)

Please add Android device tests that call `Play()` and `SeekTo()` directly from `MediaOpened` and verify playback and seek completion. The new tests invoke those operations only after polling for the event, so they do not exercise the reentrant ExoPlayer callback path that this change introduces for those consumers.

---
**PR #3466** `src/CommunityToolkit.Maui.DeviceTests/Views/SegmentedControl/SegmentedControlTests.cs:154` (https://github.com/CommunityToolkit/Maui/pull/3466#discussion_r4760621417)

Please use `AotSafeAssert.All` for all four `bool[]` checks in this test. `.github/instructions/trimming-aot.instructions.md:107` requires this helper for value-type collection assertions in device tests so they stay on the supported NativeAOT-safe assertion path.

---
**PR #3472** `src/CommunityToolkit.Maui.DeviceTests/MediaElement/MediaElementAndroid/MediaElementHostActivity.android.cs:67` (https://github.com/CommunityToolkit/Maui/pull/3472#discussion_r4796122358)

Use an explicit `MediaElementHostActivity` type pattern instead of the empty property pattern here. This preserves the null check while making the bound value's type visible, consistent with the nullability guidance in `.github/instructions/codestyle.instructions.md`.

---
**PR #3441** `src/CommunityToolkit.Maui/Behaviors/MaskedBehavior.shared.cs:21` (https://github.com/CommunityToolkit/Maui/pull/3441#discussion_r4760191856)

`maskedText` is not cleared when the view, mask, or `UnmaskedCharacter` changes, so fresh input can be mistaken for backspace. For example, after `XXX` formats `abc`, switching to `XX!` and entering `ab` leaves `ab` instead of `ab!`; reusing the behavior on a fresh entry has the same problem. Reset the cached history when attaching and whenever the mask configuration changes.

---
**PR #3465** `src/CommunityToolkit.Maui/Views/Popover/Popover.shared.cs:21` (https://github.com/CommunityToolkit/Maui/pull/3465#discussion_r4752174575)

Without `partial`, CsWinRT cannot generate the inherited WinRT interface implementations for this `ContentView` subclass, causing CsWinRT1028 to fail the Windows build. Mark both this declaration and `Popover<T>` at line 260 as `partial`, matching the existing `Popup` types.

---
**PR #3472** `src/CommunityToolkit.Maui.MediaElement/Views/MauiMediaElement.android.cs:215` (https://github.com/CommunityToolkit/Maui/pull/3472#discussion_r4796122403)

The PR description says a destroyed activity's layout is never removed, but this code always removes it and uses the window listener to do so before child detachment. Update the description to explain that ordering, the preserved-window case, and the new fullscreen cleanup in `Dispose`.

---
**PR #3467** `samples/CommunityToolkit.Maui.Sample/MauiProgram.cs:250` (https://github.com/CommunityToolkit/Maui/pull/3467#discussion_r4752439391)

This registration crashes the Sample during startup: `AddTransientWithShellRoute` immediately calls `AppShell.GetPageRoute<ColorWellViewModel>()`, but `AppShell.viewModelMappings` has no entry for that type and throws `KeyNotFoundException`. Add `CreateViewModelMapping<ColorWellPage, ColorWellViewModel, ViewsGalleryPage, ViewsGalleryViewModel>(),` to the Views mappings in `AppShell.xaml.cs` so both startup registration and gallery navigation can resolve the route.
