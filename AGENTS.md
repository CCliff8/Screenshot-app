# Snip

Screenshot and screen-recording app for macOS 15+ (AppKit, SwiftUI, ScreenCaptureKit).

## Layout
- `Sources/Snip/`: Swift code
- `Resources/`: icon and logo
- `scripts/`: icon generator and signing helper
- `Snip-session-summary.md`: notes from earlier sessions

## Run
- `./build.sh`, then `open Snip.app`
- `./install.sh` builds and copies to `/Applications`

See `README.md` for details.

## Sessions
- At start, read `STATE.md`.
- After each significant task, and on `end-sesh`, rewrite `STATE.md`: the whole current state, not a log.
- For a non-trivial feature, write a spec first (`write-feature-spec`, saved in `specs/`) and code only after approval.
- If an idea is approved but not built now, add it to `BACKLOG.md` (template in `myskills/templates/`). Before building a backlog item, check its status, the commits (`git log --grep <ID>`) and the code. When done, set it to `fatta` and put the ID in the commit message.

## Checks
Run before saying a task is done: `swift build`

## Safety
- Never force-push.
- Never delete anything outside this project.
- Never commit or print secrets (`.env`, tokens, credential files, personal data).
