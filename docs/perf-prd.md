# Sift performance backlog

A prioritized, non-breaking performance backlog. Each item is small and mechanical, and keeps current behavior. Items run one at a time, and the user makes the commits.

Order is ROI-first: the top items are the biggest per-keystroke and per-frame wins.

Done items are kept as one line. Their "current" and "target" notes described the code before the change.

---

## P0, per-keystroke hot path

- [x] 1. Gate `DebugLog.write` behind `SIFT_DEBUG=1`, so release runs do no file I/O from keystrokes.
- [x] 2. Debounce `SiftViewModel.updateQuery` by ~40 ms. The `query` updates at once, and the merged result build waits for typing to stop.
- [x] 3. Precompute `searchableApps` on the view model instead of filtering per keystroke.
- [x] 4. Build `highlightedName` once per result, not on every row render.

---

## P1, per-frame / per-event

### [ ] 5. Cap audio meter to ~20 fps and use a ring buffer instead of reallocating `bars`
- **Where**: `Sources/Sift/AudioMeterService.swift` (`tick`, `bars`, `refreshTimer`).
- **Current**: the timer (see the note below) reallocates a `[Float]`, shifts 9 elements left, publishes, invalidating the visualizer every tick regardless of audio state.
- **Target**: write into a fixed-size ring buffer indexed by a write head; publish only the array via a computed slice or rebuild only when the head wraps. Optionally pause the publishing path entirely when rms+peak have been zero for >1 s (still drain IOProc samples so the next ramp-up is instant).
- **Acceptance**: visualizer visually identical at normal volumes; CPU profile shows fewer SwiftUI invalidations; no allocations in the hot tick path.
- **Blast radius**: small, purely internal.
- **Est**: 45 min.

The timer already runs at 20 fps (`1.0 / 20.0` in `AudioMeterService.swift`).

- [x] 6. Cache `AudioService.isRunning` inside `AudioMeterService`.
- [x] 7. Cache `NSRunningApplication` lookups by PID in `refreshSources`.
- [x] 8. Reuse the backdrop window across panel opens (`PanelPlacement.presentBackdrop`). Blast radius was medium: it needs care around screen changes.

---

## P2, quality of life

- [x] 9. `FaviconCache.pendingHosts` is a `Set<String>`.
- [x] 10. Move `AppIndex.scan` off the main thread in `SettingsViewModel.init`.

### [ ] 11. Persist `AppIconCache` to disk so cold launches don't re-fetch
- **Where**: `Sources/Sift/AppIconCache.swift`.
- **Current**: in-memory only; first launch (and every relaunch) round-trips to `.app` bundles for every icon as the user scrolls/types.
- **Target**: write a PNG (or system-format) per `bundleID` into `~/Library/Caches/Sift/icons/`; load eagerly on launch into the memory cache. Invalidate on bundle modification date change.
- **Acceptance**: relaunch shows icons immediately; modified apps still pick up new icons.
- **Blast radius**: small, read-through cache.
- **Est**: 1 h.

- [-] 12. Dropped: `PsychedelicView` no longer exists in `Sources/`, so the redraw-rate change has no target.
- [x] 13. `NowPlayingService.refresh` only calls the accessor for the notification that fired.
- [x] 14. Store the `SearchField` closures on the coordinator instead of reassigning them in every `updateNSView`.

---

## Out of scope (for now)

- App-level refactors that change UX (e.g. async result rendering with progress).
- New features.
- Removing the menubar popover or other surface-level changes.

---

## Notes for sub-agents

- Build via `just build`. Don't skip the bundle step: `scripts/build-app.sh` applies the audio capture entitlement when it signs the bundle.
- After your change, return a 2–4 sentence summary: what changed, files touched, build result.
- Do **not** commit. The user owns commits.
- If a change has any user-visible risk, flag it explicitly so the user can decide whether to ship.
