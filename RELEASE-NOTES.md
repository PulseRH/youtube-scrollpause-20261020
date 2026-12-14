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
