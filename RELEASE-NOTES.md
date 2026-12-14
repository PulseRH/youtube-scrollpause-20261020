Updates ScrollPause for **YouTube 21.35.448**, the newest stable version supported by the official Morphe Patches **2.5.0** base, and adds a third selectable patch.

## New: Long press opens video menu

Touch and hold a full-width feed video, either its thumbnail or the title, channel and metadata text below it, to open the same menu as its **⋮** button. A haptic tick confirms it, and lifting your finger does not open the video. Moving the finger, a second finger, or the feed still moving cancels the long press, so scrolling is unaffected.

It is **on by default**: **Settings → Morphe → Feed → Video menu → Tap and hold to open video menu**. The first menu you open teaches it the localised label of the menu button. Until then, only videos with a duration or live badge respond. Shorts shelves, horizontal shelves and compact list rows (such as History) are not covered. It reuses the long-press handling of upstream's *Feed video actions* patch. That patch's Watch later and queue thumbnail buttons are not included.

**Pause on scroll or minimise** and **Smooth pinch zoom** are unchanged and now use Morphe 2.5's patch API. Required settings, gesture, GmsCore and playback dependencies remain automatic and hidden.

## Update

Use a current **Morphe Manager** that supports Morphe Patches 2.5.x. Refresh your existing ScrollPause source to **2.5.1**, select the patches you want, and repatch an original supported **YouTube 21.35.448** APK. This target requires Android 10 or newer. Updating the patch source alone does not change your installed YouTube app.

Remote source: https://github.com/PulseRH/youtube-scrollpause-20261020

This focused source targets normal non-root installation with GmsCore support. It does not include the complete official feature set, such as ad blocking or SponsorBlock. Combining it with the full official bundle remains unvalidated.

## Validation

The full Android build, 73 standalone policy/geometry checks, the bytecode-wrapper tests and compacted-bundle loader verification passed. The loader check requires exactly three selectable custom patches with 68 hidden dependency objects, and stable 21.35.448 compatibility declarations across their YouTube dependency graph.

Pre-release build: https://github.com/PulseRH/youtube-scrollpause-20261020/actions/runs/49198775547

No original 21.35.448 APK or connected Android device was available. Successful compilation and metadata checks do not prove real APK patching or gesture behaviour. Please confirm long-press menus on feed thumbnails and titles, held feed/comment scrolling, swipe-to-maximise, pinch/percentage/pan, minimise/PiP, and optional resume on your phone.

Unofficial derivative of Morphe Patches 2.5.0, pinned to `26846266c8c5f747507cddb92fc3965bb02e4d0c`. Complete custom source, reproducible workflow, GPLv3 licence and Section 7 notices are included. No YouTube APK is included.
