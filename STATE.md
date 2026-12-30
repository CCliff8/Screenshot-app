# Project state
Last updated: 2026-12-30, Claude (built from README, git history and journal, not from past chats)

## What it is
Snip: screenshot and screen-recording app for macOS 15+ (Swift, ScreenCaptureKit).

## Decisions (and why)
- Captures are saved to `~/Pictures/Screenshots/` and copied to the clipboard.
- Deleting from the gallery moves files to the Trash.
- Hardened runtime with a self-made signing certificate.

## Done and working
- Area and full-screen capture and recording, pause/resume, editor, gallery with multi-select, settings, recording quality improvements (2026-11-23).

## In progress / known problems
- No automated tests.

## Next step
Not defined by the owner.
