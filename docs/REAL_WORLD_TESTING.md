# Real-world testing: fork integration branch (5 November 2026)

This checklist is for `test/upstream-series-20261105`. The branch combines
experimental drag, layout, lifecycle, lazy editor, and hover-resizer changes.
It is **fork-only** and must not be offered upstream as one PR.

The isolated hover branches use the upstream 3.1.1 source. This integration
branch builds on the fork's existing lazy-editor work. Neither an unsigned
CI build nor static source checks proves macOS UI behaviour.

## Safe installation on Chris's Mac

Use the canonical `/Users/chrisd/Documents/MacsyZonesFork` checkout, signing
team and bundle identity from [FORK.md](FORK.md). Keep exactly one installed
`/Applications/MacsyZones.app` and one running process. Do not launch a built
app directly from Xcode or use a second app identity.

```sh
scripts/status.sh
scripts/build.sh --check test/upstream-series-20261105
scripts/build.sh --release test/upstream-series-20261105
scripts/install.sh test/upstream-series-20261105
scripts/status.sh
```

The installer intentionally leaves MacsyZones stopped. Verify the signature,
bundle ID and source commit, then launch the canonical app from Applications.
The scripts retain backups and logs under ignored `.local/`.

## Manual acceptance checklist

- [ ] On a fresh/default settings file, hover snap resizers are off.
- [ ] An already saved `showSnapResizersOnHover=true` preference remains on.
- [ ] Turn hover resizing on, hover a boundary of snapped windows, then leave
      it. Handles appear only near valid boundaries and disappear on exit.
- [ ] Turn hover resizing off with a handle visible. It disappears immediately.
      Turning off Snap Resize has the same effect.
- [ ] Re-enable hover and drag a resizer. It stays alive until mouse-up; the
      snapped windows settle correctly and the handle can be dismissed.
- [ ] Switch between layouts and displays, Save/Cancel edits repeatedly, and
      delete/recreate zones. Watch for retired windows and stale controls.
- [ ] On the M1 Max with both 4K externals plus the built-in panel, test Shift
      drag with zero delay, delayed activation, quick release and repeated snaps.
- [ ] Check screen disconnect/reconnect, different scaling, and Spaces.
- [ ] Run 20 Edit Zones open/close cycles and 20 layout switches. Compare idle
      CPU and NSWindow/NSHostingView allocations before and after with Instruments.
- [ ] Sample drag latency and responsiveness on the same three-display setup.
      Record the actual measurements and any regressions with source SHA.

Report failures against the specific review branch where possible. Keep
screen recordings, logs, source revision and reproduction steps together.

## Validation recorded before live testing

- `git diff --check` and shell script syntax checks on Linux: passed.
- Native `xcodebuild`, Swift lifecycle checks, signed installation and real
  macOS mouse/display testing: **pending** at creation of this branch.
