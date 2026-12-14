# ScrollPause custom patches for Morphe

Unofficial derivative of Morphe Patches. Current custom bundle: **2.5.1**, based on upstream **2.5.0**, targeting **YouTube 21.35.448** (Android 10+), the newest stable YouTube version Morphe 2.5.0 supports. Use a current Morphe Manager that supports Morphe Patches 2.5.x (Patcher 2.8).

## Install or update

In Morphe Manager, add this repository as a remote source:

`https://github.com/PulseRH/youtube-scrollpause-20261020`

If already added, refresh **ScrollPause custom patches**, select version **2.5.1**, and repatch an original supported **YouTube 21.35.448** APK. Updating the source alone does not change the installed YouTube app.

The source exposes only:

- **Pause on scroll or minimise**
- **Smooth pinch zoom**
- **Long press opens video menu**

Select any combination. Settings, gesture hooks, extensions, and GmsCore/playback support are automatic hidden dependencies. This focused bundle is intended for a normal non-root install using GmsCore. Other official features, including ad blocking and SponsorBlock, are not included. Combining it with the complete official bundle has not been validated and may duplicate shared hooks.

Download compiled bundles and complete source from [releases](https://github.com/PulseRH/youtube-scrollpause-20261020/releases/latest).

## Behaviour

Find the custom switches under **YouTube → Settings → Morphe → Video**.

- **Pause when scrolling** is on by default. A confirmed RecyclerView list drag can pause a regular video while the finger remains down, even if the video stays visible. Actual scrolling and movement beyond touch slop are required. Unconfirmed scroll sources retain the release-plus-250-ms fallback. Player transitions, interception, pinches, panning, and video changes cancel pending scroll pauses.
- **Pause when minimised** is on by default. Entering the mini-player, PiP, or background pauses a regular video. Rotation is excluded. Opening another fullscreen activity can also stop the main activity and pause it.
- **Resume when scrolling stops** is **off by default**. If enabled, it resumes only an acknowledged scroll-owned pause, after finger release and 0.8 seconds of inactivity. Manual controls, video/player changes, backgrounding, and switching the option off cancel ownership. It does not resume a manual or minimise pause.
- **Tap and hold to open video menu** (under **Settings → Morphe → Feed → Video menu**) is on by default. Touching and holding a full-width feed video, either its thumbnail or the title/channel/metadata text below it, opens the same menu as its ⋮ button, with a haptic tick, and the release does not open the video. Moving the finger by more than half the touch slop, adding a second finger, or the feed moving cancels it, so scrolling is unaffected. The first menu you open is used to learn the localised menu-button label; until then only cards with a duration or live badge respond. Shorts shelves, horizontal shelves, and compact list rows (such as history) are not affected. This reuses the long-press handling of upstream's *Feed video actions*; its Watch later and queue thumbnail buttons are not included.
- **Smooth pinch zoom** is on by default. Fullscreen pinches zoom continuously from 1× to 8×, without the native zoom-to-fill snap. A label such as **1.1× · 110%** hides about 0.9 seconds after movement stops. Drag cropped video with one finger to pan within the actual video bounds; the bottom control strip remains available for seeking. There is no kinetic pan fling.

Turn off YouTube's own **Zoom to fill** option for a fitted 1× starting image. Custom zoom takes priority over fullscreen stretch/fill and restore-pinch workarounds. **Disable pinch-to-zoom gesture** still disables zoom. Turning custom zoom off returns to native handlers; reopen the video after changing it. Zoom resets on a new video or leaving fullscreen. Shorts and inline feed previews are excluded from custom pause handling.

## Compatibility and verification

Pinned upstream: [26846266c8c5f747507cddb92fc3965bb02e4d0c](https://github.com/MorpheApp/morphe-patches/commit/26846266c8c5f747507cddb92fc3965bb02e4d0c), Morphe Patches **2.5.0**. That base declares stable support for **21.35.448** (21.45–21.47 are experimental upstream and are not the target here). The custom patches use its unified `patch { }` API.

The [2.5.1 build](https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/49198775547) passed all checks: 73 standalone policy/geometry checks, the bytecode-wrapper tests, a full Android build, and a compacted-archive loader check. The archive check requires exactly three selectable patches, resolves their 68 hidden dependency objects without untrimmed main classes on the classpath, and checks stable 21.35.448 metadata throughout the YouTube dependencies. Unused classes and Music/Reddit extension payloads are removed conservatively.

These checks do not patch a real YouTube APK or test Android touch behaviour. No original 21.35.448 APK or connected device was available here. Verify held feed/comment scrolling, long-press menus on feed thumbnails and titles, swipe-to-maximise, pinch/percentage/pan, minimise/PiP/Home, manual pause, and default-off optional resume on your phone.

## Reproduce the build

Run the repository's **Build ScrollPause** GitHub Actions workflow. It fetches the pinned upstream commit, applies `scrollpause.patch`, runs the tests, verifies the trimmed bundle, and builds the importable `.mpp`. Package downloads use the job's built-in token with read-only package permissions; no personal token is stored in source.

For a local Windows build, run `Prepare-Source.ps1` to create a fresh `upstream` folder. Use Java 21, Python 3 available as `python3`, Android SDK, and credentials with access to Morphe's Maven registry. Then run `./gradlew.bat :patches:test --tests app.morphe.patches.youtube.layout.player.fullscreen.SmoothZoomCallbackTest :patches:buildAndroid` inside `upstream`. Keep credentials outside source control. Outputs are under `patches/build/libs`.

## Source and licence

`scrollpause.patch` includes the complete custom changes and tests against the pinned base. Original copyright, GPLv3 licence, and additional Section 7 terms are preserved in `LICENSE` and `NOTICE`. No YouTube APK, decompiled YouTube code, or credentials are included.
