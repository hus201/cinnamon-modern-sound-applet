# Changelog

All notable changes to **Modern Sound** are documented in this file.

## [1.3.0]

### Added

- **Adaptive device-list scrolling** — expanded input and output lists scroll within a height cap based on the applet's monitor height.
- **Middle-click panel actions** — configurable plain and Shift+middle-click (mute output/input, combined mute, play/pause via MPRIS).
- **100% slider mark** when Cinnamon overamplification is enabled.
- **Sound Change Effects** — toggle volume change sound on output adjustments; mic volume changes stay silent.
- **Optional volume OSD** on panel icon scroll (uses Cinnamon media-keys OSD; correct bar mapping above 100%).
- **Tooltip setting** — show volume percentage or **Sound** label on panel hover.
- **Panel volume percentage** — optional `N%` label next to the panel icon.
- **Shift + scroll** on panel icon to adjust mic volume; plain scroll adjusts output.
- **Configurable volume scroll step** (1–10%) for panel and menu sliders.
- **Invert scroll direction** for panel and menu sliders.
- **Menu section toggles** — show/hide quick actions, application volumes, and the input device row.

### Changed

- Menu styling follows the **active Cinnamon shell theme** (standard popup menu classes; layout-only custom CSS).
- Master, mic, and app sliders use **`PopupSliderMenuItem`** like the official sound applet.
- Scroll step math matches Cinnamon's norm-based stepping (including overamplification).
- **Device list selection** — selected input/output rows use a thin theme-colored outline (`sliderActiveColor`) instead of radio/check icons; hover uses the theme highlight.
- **Native module importer** — local modules load via `Extension.getCurrentExtension().imports` on Cinnamon 6.8+, with an `imports.applets[UUID]` fallback for 6.0–6.6; replaces deprecated `require()` / `module.exports` (exports are now top-level `var` / `function`).
- Device list scroll view uses **`St.PolicyType`** instead of `Gtk.PolicyType` (Gtk APIs are not available in the Cinnamon runtime).
- Test suite expanded (250+ offline tests under GJS).

### Fixed

- GSettings overamplification listener cleaned up on applet removal.
- Panel scroll OSD updates above 100% volume when overamplification is on.
- Device selection matched **UI device ids** from `active-output-update` / `active-input-update` (not Pulse stream indexes), so the correct device stays highlighted.
- Master/mic slider width no longer shrinks when opening or closing device lists.

---

## [1.2.0]

### Added

- **Overamplification support** — when Cinnamon's *Allow volume above 100%* setting is enabled, master volume (menu slider, panel scroll) can go up to 150%.
- **Panel icon tooltip** — hover the sound icon to see the current volume percentage (e.g. `Volume: 78%`), including values above 100% when overamplification is on.

### Changed

- Shared **`volumePercent`** utility for consistent percentage display across the panel tooltip, master slider, and mic slider.
- Panel scroll volume uses shared **`adjustStreamVolume`** with a configurable max when overamplification is enabled.

---

## [1.1.0]

### Added

- **Scroll wheel on panel icon** — scroll up/down on the sound icon to raise or lower master volume (5% per step).
- **Input device picker** — choose the active microphone from the menu, with the same expandable radio list used for outputs.
- **Settings: hide single device rows** — optionally hide the output or input device row when only one device is available (Configure Applet → Devices).

### Changed

- Refactored the codebase for maintainability:
  - Shared **device picker** widget for input and output devices.
  - Shared **stream volume slider** base for master, mic, and per-app volume rows.
  - **`handlers/`** for panel events (scroll) and **`utils/`** for icon resolvers and scroll volume math.
- Unified device picker styling under `modern-sound-device-*` CSS classes.

---

## [1.0.0]

### Added

- Initial release on Cinnamon Spices.
- Master volume and mic volume sliders with percentage.
- Output device picker with expandable device list.
- Per-application volume controls for active audio streams.
- Quick actions: Mute Sound, Mute Mic, Open Settings.
- Keyboard shortcut to open the menu (default: `Shift+Super+S`).
- Offline test suite and development link scripts.
