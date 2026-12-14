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
