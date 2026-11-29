# Next increments

- [x] Persist the last-used lock preference (AsyncStorage) so re-opening the app remembers whether the user had it locked. Done, along with a local rotation history in a toggleable Stats panel (`lib/stats.js`, `hooks/`).
- [x] Add haptics (`expo-haptics`) on rotate/lock/unlock for tactile feedback. Done with a persisted on/off toggle; no-op on web / when module missing.
- [x] Animate the `PhoneIndicator` transition between portrait/landscape instead of an instant dimension swap. Done via `Animated.timing` + shortest-turn cumulative angle math in `lib/rotation.js`, respecting reduced motion.
- Replace the emoji glyphs in `constants/orientation.js` / `PhoneIndicator` with proper SVG icons for crisper rendering across devices.
- [x] Flush dwell time to storage when the app is backgrounded, gate the live dwell total on `seeded` so it can't flash a stale figure, and add an opt-in "export stats as JSON" action.
- Verify the restore-lock path on a real device (saved lock re-applied on launch, logged as `restore`), and add a component test for `StatsPanel` once a RN test runner is set up.
- [x] Fix a dwell-time bug where returning from background never reset `currentSince`, silently adding background time to whatever orientation was active; added `resumeDwell` (`lib/stats.js`, `hooks/useRotationStats.js`) called on the AppState `active` transition.
- [x] Fix orientation-change-before-active-event ordering: `record()` now checks an `appActiveRef` (kept in sync by the AppState listener) and, when backgrounded/inactive, calls `resumeDwell` with a single captured timestamp before recording, so a sensor event reaching App.js before the `active` callback fires can no longer mis-credit background time to the old orientation (`hooks/useRotationStats.js`).
- [x] Add a focused test for the `appActiveRef` guard (simulate a sensor event arriving between the `background` and `active` AppState transitions). Done by extracting the guard logic into a pure `recordOrientationGuarded` (`lib/stats.js`) and covering it with plain-node tests in `scripts/stats.test.js`, no RN test runner needed.
- Re-check dwell semantics for the iOS `inactive` state specifically — it's currently treated the same as `background`; confirm that's right on a real device.
- [x] Fixed `isCode` in `lib/stats.js` accepting any positive integer as a valid orientation code (only 1-4 are real); corrupt/tampered saved data and out-of-range sensor codes are now dropped instead of silently accepted.
- [x] Made `PhoneIndicator` screen-reader friendly: wrapper `View` now has `accessible`/`accessibilityRole="image"`/`accessibilityLabel` (via `getLabel`) so VoiceOver/TalkBack announce the orientation instead of reading raw emoji.
- [x] Fixed `StatsPanel`'s export snapshot going stale: "Reset stats" (destructive confirm) and "Hide stats" now both call `setExportText(null)` alongside `onReset`/`onToggle`, so a reopened export can no longer show pre-reset or pre-hide data.
