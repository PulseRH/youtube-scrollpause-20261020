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
