# Project state
Last updated: 2026-12-31, Claude (checked against the repo: `swift build` passes, main in sync with origin, no uncommitted changes)

## What it is
Snip: screenshot and screen-recording app for macOS 15+ (Swift, ScreenCaptureKit), like the Windows Snipping Tool. Public repo.

## How the owner wants to work here
- Claude `Co-Authored-By` lines in commits are fine (decided 2026-12-30).
- README in plain language, not AI-sounding.
- After a change: rebuild, install to /Applications (`./install.sh`), push when asked.

## Decisions (and why)
- Installed in /Applications so Spotlight and Raycast find it.
- Multi-select by dragging (also starting outside thumbnails) and Cmd-click, instead of a Select button.
- Shutter sound, with a setting to turn sounds off.
- A new capture opens directly in the editor.

## Done and working
- Area and full-screen capture and recording with pause/resume, editor, gallery with bulk delete (to Trash), settings, right-click Copy.
- Higher recording quality (bitrate, H.264 High, sRGB), pushed 2026-11-23.

## In progress / known problems
- The recording quality fix was not confirmed with a test clip in chat.
- `swift build` alone does not update the installed app; use `./install.sh`.
- If the project folder moves, delete `.build/arm64-apple-macosx/release` before building (stale module cache path).
- No `BACKLOG.md` or `specs/` yet.
- No automated tests.

## Next step
Record a short clip to check quality. Offered and not decided: quality setting or HEVC.
