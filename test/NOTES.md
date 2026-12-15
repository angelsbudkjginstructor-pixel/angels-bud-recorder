# Angels Bud Recorder: Version 3.3 test notes

Prepared by Hafifi-115 KJG, Angels Bud Academy

## What changed (change log)

**3.3 (15 Dec 2026)**
- "Video call" and "My screen" no longer stop when the microphone is busy. Before, the shared call screen was thrown away and the student saw "Another app is using the camera or microphone".
- The recorder now tries the microphone 4 ways before giving up:
  1. the microphone the student chose
  2. the same again after a short wait (0.8 seconds)
  3. the laptop's default microphone
  4. the default microphone with sound cleaning (echo and noise removal) switched off
- If it is still busy, the student sees **Record anyway** (call screen + call sound, with a clear warning that their own voice will probably be missing) and **Choose again**.
- Simple fix steps for students show on screen, plus a "Teacher help" part with the Windows sound setting.
- "Just me" still needs the camera and microphone, but it also tries 4 ways first and gives clearer help.
- Small fix: if Stop fails inside the browser, the recording is still turned into a video.

## The test link

- Test page: https://angelsbudkjginstructor-pixel.github.io/angels-bud-recorder/test/
- Pretend the microphone is busy (works on any laptop): https://angelsbudkjginstructor-pixel.github.io/angels-bud-recorder/test/?busymic
- The test page shows an orange TEST tag, and keeps its crash-recovery copies apart from the real recorder.
- `?busymic` only works on the /test/ link. On the real link it does nothing.

## How to put it live (handover)

1. Copy `test/index.html` over the main `index.html`. The file is the same on both links: it finds out by itself whether it is on /test/.
2. Leave the `test/` folder in place for the next test, or delete it.
3. Open the real link, press Ctrl+Shift+R once, and check the bottom of the page says Version 3.3.

## What was tested (offline, fake camera and microphone, 35 checks, all passed)

1. Video call, microphone always busy: tries 4 times in the right order, keeps the shared screen, shows Record anyway + fix steps, records picture and call sound after Record anyway, Stop gives the video.
2. Microphone busy once, then free: no warning, records normally.
3. Chosen microphone busy, default free: uses the default, no warning.
4. Microphone blocked (not busy): no retries, Record anyway with "blocked" help, no fix steps.
5. Microphone busy and call sound not shared: both warnings, sound bar hidden.
6. My screen, microphone busy: Record anyway with "your voice will be missing".
7. Just me, always busy: tries 4 times, back to first screen with the new help text.
8. and 9. Just me and Video call when everything works: same as before (one try, records straight away).
10. and 11. `?busymic` works on the test link and is ignored on the real link.

Not tested here: a real Windows laptop with a real busy microphone. Please try the test link on the student's laptop.
