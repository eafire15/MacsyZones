# Proposed upstream contribution series

MacsyZones is maintained by **Oğuzhan Eroğlu**. These are candidate changes to
offer for his review, after local testing and Chris's explicit approval. The
fork retains its own packaging, configuration and release workflow. **No
upstream branches or pull requests have been created from this plan.**

Start from upstream `rohanrhu/MacsyZones` 3.1.1 (`2d5ce44`), refreshing `main`
before preparing each proposal. Extract the smallest relevant source diff;
the fork's combined commit history is not itself a clean upstream patch series.
Keep one purpose per PR, its own tests, and plain-language AppKit/AX comments.

| Order | Proposed PR | Primary change | Dependency |
| --- | --- | --- | --- |
| 1 | `review/01-hover-resizer-lifecycle` | Close ghost hover handles, cancel pending work and register global mouse monitoring only while enabled. | Independent |
| 2 | `review/02-hover-default-off` | Set hover resizers off by default for new/reset preferences; preserve saved choices. | Independent product decision |
| 3 | `fix/snap-frame-corrections` | Validate AX window frames, bound retries, avoid stale corrections and stale release targets. | Independent; compare with upstream #102 |
| 4 | `perf/fast-snap-overlay` | Avoid overlay fades, redundant AX reads and unchanged-frame writes on the hot drag path. | Independent after measurements |
| 5 | `feat/snap-key-delay` | Separate Snap Key delay with zero default and reliable cancellation. | Independent |
| 6 | `fix/retired-window-lifecycle` | Detach/close deleted zone and grid windows; break ownership cycles and cancel work. | Independent |
| 7 | `perf/lazy-zone-editor` | Create editor windows only on entering Edit Zones and dispose on exit. | Requires 6; submit after 6 is accepted |

The order is a review strategy, not a release schedule. The UI tests below
could move an item later or lead to a smaller additional patch. Grouping
corrections with performance work would obscure the observed behaviour changes.

## Existing fork review checkpoints

- **5 November fork staging:** [`review/01-hover-resizer-lifecycle`](https://github.com/chriscoveries/MacsyZones/tree/review/01-hover-resizer-lifecycle) and [`review/02-hover-default-off`](https://github.com/chriscoveries/MacsyZones/tree/review/02-hover-default-off) are narrow, upstream-based branches. The combined [`test/upstream-series-20261105`](https://github.com/chriscoveries/MacsyZones/tree/test/upstream-series-20261105) incorporates the earlier lifecycle/drag/editor work and both hover changes. It is for macOS testing only, never as a PR head. Follow [REAL_WORLD_TESTING.md](REAL_WORLD_TESTING.md).
- Window teardown is in [`sync/memory-lifecycle-20261024`](https://github.com/chriscoveries/MacsyZones/tree/sync/memory-lifecycle-20261024), built successfully by the [fork's macOS CI](https://github.com/chriscoveries/MacsyZones/actions/runs/39970254733).
- Lazy zone editor is developed as a *stacked* fork-only change on top of that
  teardown checkpoint. Compare the two branches to inspect editor changes in
  isolation. Its own CI and real-macOS UI test remain the acceptance gates.
- The snap-speed, timer and overlap work currently coexist on the integration
  branch. Before submission, reconstruct items 3–5 against upstream so each
  PR contains only the advertised changes. Avoid cherry-picking combined
  commits that touch several behaviours at once.

- Upstream [PR #119](https://github.com/rohanrhu/MacsyZones/pull/119) proposes drop anchors for overlapping centered zones. Hold our modifier-click editor cycling as a separate optional follow-up until that proposal is resolved; the two affect related UI but solve different interactions.

## Reviewer evidence to gather

- **1: Hover lifecycle:** opt-in handles appear and disappear reliably, live
  setting changes take effect, and handles survive an in-progress resize.
- **2: Preference:** new/reset settings default off, saved true remains true.
- **3: Alignment:** exact before/after window rectangles for normal and
  minimum-size-constrained apps; rapidly snap twice while a correction is
  pending; repeat across screens and Spaces.
- **4: Latency:** overlay appearance and mouse-to-hover timing with a fixed
  workload, sampled before and after on the same Mac; capture idle CPU too.
- **5: Modifier timing:** default zero, custom delay, release during delay,
  settings migration and changing the key mid-drag.
- **6: Window retirement:** repeated zone and layout delete/undo, Save and
  Cancel; inspect NSWindow/NSHostingView counts after cleanup.
- **7: Lazy editor:** first and repeated Edit Zones entry time, Save/Cancel,
  smart gap, keyboard modifiers, screen changes, memory at idle and after exit.

Keep screenshots/logs concise. The existing unsigned Release CI build and
model assertions are useful compiler and source checks; AppKit behaviour and
the approximately 250 MB memory observation still need a controlled macOS run.

## Fork-only work

Keep the bundle identity, signing team, login item registration, update guard,
personal paths, release scripts, local readmes and optional support-reminder
setting in this fork. Upstream already merged earlier lazy-layout/QuickSnapper
improvements, so do not resubmit them. The historical PR map lives in
[PULL_REQUESTS.md](PULL_REQUESTS.md).

Prepare drafts and branch comparisons privately. Obtain Chris's authorisation
before opening a PR, pushing to the upstream repository, or contacting its
maintainer. Credit the original design and describe measured results precisely.
