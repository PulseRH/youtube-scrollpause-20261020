# [2.5.4](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v2.5.4-scrollpause.1) (2026-12-14)

Fix for the all-in-one ScrollPause source: every official **Morphe Patches 2.5.0** patch plus the three ScrollPause patches, for **YouTube 21.35.448**.

## Fix

- **A partial swipe down no longer resets zoom to 100%.** YouTube reports a "sliding out of fullscreen" state as soon as a swipe down starts, and smooth zoom treated that as leaving fullscreen. Now, while the swipe is in progress, smooth zoom steps aside: the picture shows unzoomed so YouTube's own swipe animation works normally. If you let go before it exits, your zoom level and framing come back. Zoom resets only when you actually leave fullscreen.

Also included from 2.5.3: half as sensitive pinch zoom, and swipe down to exit while zoomed when the top of the picture is at the top of the screen.

## Update

Use **only this source**: keep the official Morphe source turned off. Refresh ScrollPause to **2.5.4** and repatch an **original, unmodified YouTube 21.35.448 APK**.

## Validation

The full Android build, 96 standalone policy/geometry checks (including new zoom lifecycle checks), bytecode-wrapper tests, and the all-in-one archive check (289 official + 3 custom patches) passed.

Not tested on a real APK or device. Please check that a partly done swipe down keeps your zoom and framing, and that a completed one still exits fullscreen.

Unofficial derivative of Morphe Patches 2.5.0, pinned to `26846266c8c5f747507cddb92fc3965bb02e4d0c`. Complete source, reproducible workflow, GPLv3 licence and Section 7 notices included. No YouTube APK is included.


# [2.5.3](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v2.5.3-scrollpause.1) (2026-12-14)

Smooth pinch zoom changes for the all-in-one ScrollPause source: every official **Morphe Patches 2.5.0** patch plus the three ScrollPause patches, for **YouTube 21.35.448**.

## Changes

- **Half as sensitive pinch zoom.** Each pinch is applied at half strength: spreading your fingers to twice their distance now zooms about 1.41× instead of 2×, so fine framing is easier. The 1× to 8× range is unchanged and takes twice the finger travel.
- **Swipe down to exit fullscreen while zoomed.** Before, this only worked at 100%. Now a swipe down exits when it *starts* with the top of the picture already at the top of the screen (or the picture is no taller than the screen) and it is mostly downward. If the top of the picture is still above the screen, the same swipe moves the framing down as before, and reaching the edge part way through a drag never exits. Lift your finger, then swipe again to exit.

Long press opens video menu and Pause on scroll or minimise are unchanged.

## Update

Use **only this source**: keep the official Morphe source turned off. Refresh ScrollPause to **2.5.3** and repatch an **original, unmodified YouTube 21.35.448 APK**.

## Validation

The full Android build, 89 standalone policy/geometry checks (including new zoom sensitivity and swipe-down edge checks), bytecode-wrapper tests, and the all-in-one archive check (289 official + 3 custom patches) passed. Build: https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/49244227961

Not tested on a real APK or device. Please check pinch feel, swipe-down exit with the picture's top at the edge, and that swipes down while the top is above the screen still pan.

Unofficial derivative of Morphe Patches 2.5.0, pinned to `26846266c8c5f747507cddb92fc3965bb02e4d0c`. Complete source, reproducible workflow, GPLv3 licence and Section 7 notices included. No YouTube APK is included.


# [2.5.2](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v2.5.2-scrollpause.1) (2026-12-14)

**ScrollPause is now an all-in-one source.** It contains every official **Morphe Patches 2.5.0** patch plus the three ScrollPause patches, for **YouTube 21.35.448**.

## Why

2.5.1 carried private copies of base patches (settings, GmsCore support, branding). Using it together with the official Morphe source applied those twice, and patching failed with *Provided APK is already modified with Morphe patches*. Now one source holds everything, and each base patch runs once.

## Update — important

1. In Morphe Manager, **turn off or remove the official Morphe Patches source** (or deselect all its patches). Do not use both sources together.
2. Refresh the ScrollPause source to **2.5.2**.
3. Select the official patches you want (Morphe's usual defaults are pre-selected), plus any of **Pause on scroll or minimise**, **Smooth pinch zoom** and **Long press opens video menu**.
4. Patch an **original, unmodified YouTube 21.35.448 APK**, not an already patched one. Android 10 or newer.

## Changes

- All 289 official Morphe Patches 2.5.0 patches are included, unchanged, with their usual defaults.
- **Long press opens video menu** now selects the official **Feed video actions** patch instead of copying its hooks. *Tap and hold to open video menu* (Settings → Morphe → Feed → Video menu) defaults to **on**. The Watch later thumbnail button stays off by default.
- The custom patches no longer force GmsCore support, so root installs work as with the official source.
- Pause on scroll or minimise and Smooth pinch zoom are unchanged.

## Validation

The full Android build, 73 standalone policy/geometry checks, bytecode-wrapper tests, and an archive loader check passed. The loader check requires all 289 official patches exactly once plus exactly the three custom ones (292 loaded), and checks that the custom patches use the exported official patch objects. Build: https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/49201935859

No original 21.35.448 APK or Android device was available for testing. Please confirm on your phone that patching succeeds with only this source selected, along with long-press menus on feed thumbnails and titles, held feed scrolling, pinch/pan, and minimise/PiP pausing.

Unofficial derivative of Morphe Patches 2.5.0, pinned to `26846266c8c5f747507cddb92fc3965bb02e4d0c`. Complete source, reproducible workflow, GPLv3 licence and Section 7 notices included. No YouTube APK is included.


# [2.5.1](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v2.5.1-scrollpause.1) (2026-12-14)

Rebases the custom patches on the official Morphe Patches **2.5.0** base and targets **YouTube 21.35.448**, the newest stable version that base supports. Adds a third selectable patch:

- **Long press opens video menu**: touching and holding a feed video's thumbnail or the text below it opens that video's ⋮ menu. It is on by default under **Settings → Morphe → Feed → Video menu**. It reuses upstream's feed card touch handling, so moving, scrolling, or a second finger cancels it.

**Pause on scroll or minimise** and **Smooth pinch zoom** are unchanged. Build: https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/49198775547 (3 selectable patches, 68 hidden dependencies, 73 policy checks; no real-device or real-APK verification).


# [2.0.1](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v2.0.1-scrollpause.1) (2026-10-31)

Updates both custom patches for **YouTube 21.30.216**, using the official Morphe Patches **2.0.0** base and its updated YouTube hooks. Custom player event observers now use the current Consumer callbacks.

Only **Pause on scroll or minimise** and **Smooth pinch zoom** are selectable. Required settings, gesture, GmsCore and playback dependencies remain automatic. Held-list scroll pausing with resize protections, pause on minimise, **default-off** scroll resume, continuous zoom, brief zoom percentage, and bounded panning remain included.

## Update

Use **Morphe Manager 2.3.0**, refresh your existing ScrollPause source to **2.0.1**, and repatch an original supported **YouTube 21.30.216** APK. This target requires Android 10 or newer. Older Manager 1.x versions do not provide the Patcher 2.x runtime used by this bundle. Updating the patch source alone does not change your installed YouTube app.

Remote source: https://github.com/PulseRH/youtube-scrollpause-20261020

This focused source targets normal non-root installation with GmsCore support. It does not include the complete official feature set, such as ad blocking or SponsorBlock. Combining it with the full official bundle remains unvalidated.

## Validation

The full Android build, 73 standalone policy/geometry checks, five bytecode-wrapper tests, and compacted-bundle loader verification passed. The final bundle is 10,908,034 bytes and contains two selectable entries with 52 hidden dependency objects.

Build: https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/41216517148 . The loader check requires exactly two selectable custom patches and checks stable 21.30.216 compatibility declarations across their YouTube dependency graph, with untrimmed main outputs excluded.

No original 21.30.216 APK or connected Android device was available. Successful compilation and metadata checks do not establish real APK patching or gesture behaviour. Please confirm held feed/comment scrolling, swipe-to-maximise, pinch/percentage/pan, minimise/PiP, and optional resume on your phone.

Unofficial derivative of Morphe Patches 2.0.0, pinned to `6cb8e6b6ee425eda8a854e026507286359f38a32`. Complete custom source, reproducible workflow, GPLv3 licence and Section 7 notices included. No YouTube APK is included.


# [1.47.6](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v1.47.6-scrollpause.1) (2026-10-20)

Makes ScrollPause a focused source with exactly two selectable patches:

- **Pause on scroll or minimise**
- **Smooth pinch zoom**

Required settings, gestures, extension hooks, and normal non-root GmsCore/playback support are automatic hidden dependencies. Unrelated official patches are no longer selectable. Ad blocking, SponsorBlock, and the complete official feature set are not part of this focused bundle.

The importable bundle is 8,208,688 bytes, about 29% smaller than 1.47.5 (11,539,653 bytes). 1,078 unused archive entries, including unrelated patch classes and Music/Reddit extension payloads, are removed. Complete reachable classes are retained conservatively, including class references in descriptors and reflection strings. The build checks the resulting archive with Morphe's patch loader, using no untrimmed main classes on its classpath, and requires exactly the two custom entries plus their 45 hidden dependency objects.

The behaviour from 1.47.5 remains: immediate pause on confirmed held list scrolling with resize protections, pause on minimise, optional resume after scrolling **off by default**, continuous pinch zoom, brief zoom percentage, and bounded panning.

## Update

Refresh your existing ScrollPause source to **1.47.6** and repatch an original supported **YouTube 21.20.405** APK. Select either or both custom patches. This bundle is intended for a normal non-root install using GmsCore; it automatically includes that support. Updating the source alone does not change the installed YouTube app.

Use this source as the selected patch bundle. Combining it with the full official bundle has not been validated and could duplicate shared hooks.

## Validation

The full Android build, 73 standalone policy/geometry checks, five bytecode wrapper tests, and compact-bundle loading verification passed. Build: https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/39484362481 . Real YouTube APK patching and phone gesture behaviour still require confirmation.

Unofficial derivative of Morphe Patches 1.47.0. Pinned upstream revision, complete source changes, reproducible build/test workflow, GPLv3 licence and Section 7 notices are included. No YouTube APK is included.


# [1.47.5](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v1.47.5-scrollpause.1) (2026-10-20)

Improves **Pause on scroll or minimise** so confirmed list scrolling can pause a video while the finger is still down, without removing the player-resize protections.

The patch now observes touches delivered to YouTube's RecyclerView lists. When a single-finger list drag produces a real scroll notification, it uses the immediate pause path rather than waiting for release. Player transitions, parent touch interception, pinches, cropped-video panning, and video changes cancel list confirmation and pending scroll pauses.

Unknown scroll sources retain the conservative release-plus-250-ms fallback. This is intended to improve feed/comment list drags while retaining the swipe-to-maximise fix; phone confirmation is still required.

Smooth zoom, the brief percentage label, bounded panning, pause-on-minimise, and the default-off **Resume when scrolling stops** option remain included. If resume is enabled, it still waits for finger release and scroll inactivity before resuming a scroll-owned pause.

## Update

Update the ScrollPause source to **1.47.5**, confirm that version is selected, and repatch your original **YouTube 21.20.405** APK using the ScrollPause source. Keep **Pause on scroll or minimise** selected, plus **Smooth pinch zoom** if wanted. Updating the source alone does not alter the installed YouTube APK.

## Validation

Full Android build passed, along with 73 standalone policy/geometry checks and 5 bytecode wrapper tests. The 21 scroll/resize checks include immediate pause before release for a confirmed list, cancellation on resize/interception, and preservation of the conservative path for unconfirmed gestures. The source uses a framework onTouchEvent override with no added scratch-register requirement.

These checks do not establish real YouTube APK or Android touch behaviour. Please verify holding-and-scrolling in the feed/comments, swiping up to maximise, pinch/pan, minimising, and optional resume on your phone.

Unofficial derivative of Morphe Patches 1.47.0. Source changes, pinned upstream revision, reproducible build/test workflow, GPLv3 licence and Section 7 notices are included. No YouTube APK is included.

# [1.47.4](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v1.47.4-scrollpause.1) (2026-10-20)

Enhances **Smooth pinch zoom** with a brief zoom label and bounded drag-to-pan, while retaining continuous 1×–8× zoom without the native snap to fill.

- Shows a label such as **1.1× · 110%** during zoom and pan, then hides it after about 0.9 seconds without movement.
- Drag with one finger to pan when video content is cropped. Movement is clamped to the actual video edges; axes that are not cropped stay centred. The bottom control strip remains available for seekbar interaction.
- Taps and multi-touch gestures continue to the player. A real pan cancels the prior view touch stream and is excluded from scroll-to-pause/resume. Two-finger pinch can resume after a pan.
- Leaving fullscreen, changing videos, zooming back to 1×, or disabling the feature restores the view transform and clears panning offsets. The label clears on fullscreen exit/video change.

The register-safe callback fix, swipe-to-expand pause fix, and **Resume when scrolling stops** option remain included. Automatic scroll resume still defaults to **off**.

## Install

Update your ScrollPause source to **1.47.4**, confirm that version is selected, and repatch an original **YouTube 21.20.405** APK. Select **Smooth pinch zoom** and the pause patch if wanted. Updating the source alone does not change the installed YouTube APK.

Keep YouTube's **Zoom to fill** and Morphe's **Disable pinch-to-zoom gesture** off. Reopen the video after changing zoom settings. The percentage is relative to the fitted starting image. Pan follows the finger; kinetic fling panning is not implemented.

## Validation

Full Android build and all 63 standalone policy/geometry checks plus 5 bytecode wrapper regression tests passed. The published bundle was checked for the panning extension and its checksum verified. These tests do not establish real APK or Android device behaviour; please confirm zoom, the transient label, panning, seekbar access, and pinch-after-pan on your phone.

This is an unofficial derivative of Morphe Patches 1.47.0. Source changes, pinned upstream revision, reproducible build/test workflow, GPLv3 licence and Section 7 notices are provided. No YouTube APK is included.

# [1.47.3](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v1.47.3-scrollpause.1) (2026-10-20)

Fixes the **Smooth pinch zoom** patching failure reported on YouTube 21.20.405: `Could not find a free register from startIndex: 0 excluding: [0, 1]`.

Pinch callbacks now use separate wrapper methods with an explicit scratch register. The native callback is preserved under a separate name and called when smooth zoom is disabled. Three bytecode regression fixtures cover the two-register void callback and both boolean callbacks.

Adds **Resume when scrolling stops** under YouTube → Settings → Morphe → Video. It defaults to **off**. When enabled, videos paused by scroll-to-pause can resume after 0.8 seconds without scrolling. It waits for a pause acknowledgement. Existing manual pauses and minimise pauses do not arm resume; video/player changes, a manual control tap, playback state changes, backgrounding, and switching the option off cancel resume. The prior swipe-to-expand fix and smooth zoom remain included.

## Install

Update your ScrollPause source to **1.47.3**, then repatch an original **YouTube 21.20.405** APK with **Pause on scroll or minimise** and **Smooth pinch zoom** selected. Updating a source alone does not alter the installed YouTube APK. Keep YouTube's Zoom to fill and Morphe's Disable pinch-to-zoom gesture off for smooth zoom. Reopen the video after changing zoom settings.

Automatic resume is optional: leave the new switch off for manual resuming.

## Validation

Full Android build passed. All 47 standalone policy checks and 3 bytecode callback regression tests passed. The new resume extension and setting were verified in the compiled bundle. The exact register-exhaustion case was tested synthetically; this build has not been applied to a YouTube APK or tested on an Android device here. Please verify pinch behaviour and automatic resume on your phone.

This is an unofficial custom derivative of Morphe Patches 1.47.0. The source archive and repository include the changes, pinned upstream revision, reproducible build/test workflow, GPLv3 licence, and Section 7 notices. No YouTube APK is included.

# [1.47.2](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v1.47.2-scrollpause.1) (2026-10-20)

Fixes **Pause on scroll or minimise** pausing the video during an upward swipe to expand the mini-player or enter fullscreen.

Scroll-to-pause now waits until the finger is released, then allows 250 ms for player-size changes to be reported. A player-type change cancels the queued scroll pause and blocks the remainder of that gesture. Pinches and cancelled touches are excluded. Actual minimising/backgrounding still uses its separate pause path.

Ordinary list scrolling still pauses playback shortly after release. Smooth pinch zoom and the existing pause settings remain included.

## Update

In Morphe Manager → Sources, update **ScrollPause custom patches** to **1.47.2**, then repatch your original **YouTube 21.20.405** APK using that source. Updating the source alone does not change the installed YouTube APK.

Keep **Pause on scroll or minimise** selected and keep **Smooth pinch zoom** selected if wanted. Existing settings can remain as they are.

## Validation

All 36 standalone checks passed: 11 pause-policy, 14 smooth-zoom, and 11 new scroll/player-resize regression checks. The Android build passed. The fix still needs confirmation on the user's phone; the reported device interaction was reproduced as gesture-policy event sequences, not on an Android device here.

This is an unofficial custom derivative of Morphe Patches 1.47.0. Source changes, pinned upstream revision, reproducible build workflow, GPLv3 licence and Section 7 notices are included. No YouTube APK is included.

# [1.47.1](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/tag/v1.47.1-scrollpause.1) (2026-10-20)

Adds **Smooth pinch zoom**, alongside **Pause on scroll or minimise**.

Smooth pinch zoom replaces YouTube's native fullscreen pinch callbacks. Zoom increases continuously from 1× through 1.1×, 1.2× and higher, up to 8×, without a fit/fill snap during the gesture or on release. Zoom is centered and resets on fullscreen exit or changing videos. Native zoom HUD and drag-to-pan are not implemented.

## Install

Update the ScrollPause source in Morphe Manager, then repatch an original **YouTube 21.20.405** APK. Select **Smooth pinch zoom**. In YouTube → Settings → Morphe → Video, the new setting defaults to on.

Turn off YouTube's built-in **Zoom to fill** setting and reopen the video for a fitted 1× starting image. Keep **Disable pinch-to-zoom gesture** off. While smooth zoom is enabled it overrides Morphe's fullscreen stretch/fill and restore-pinch workaround. Reopen the video after changing the setting.

The prior pause patch is retained. This bundle includes upstream patches, so use ScrollPause as your YouTube source. Requires patcher 1.14.0 or newer. YouTube 21.04.223 is not supported by the pinned upstream source.

## Validation

Full Android build passed. All 25 standalone checks passed (14 smooth zoom, 11 pause policy). The custom patch and extension classes were verified in the compiled bundle. APK patching and actual Android device behaviour remain unverified; treat this as an experimental custom feature until tested on your phone.

Source changes, pinned upstream revision, reproducible build workflow, GPLv3 licence and Section 7 notices are included. This is an unofficial derivative of Morphe Patches 1.47.0. No YouTube APK is included.

# 1.47.0 (2026-10-20)

Initial custom pause-on-scroll and minimise patch.
