# AGENTS.md

GNOME Shell extension: Persian (Shamsi) calendar + Islamic/Gregorian dates, official Iranian holidays, and prayer times with Azan playback. Fork of `SCR-IR/gnome-shamsi-calendar` (currently in sync with upstream `main`).

## Project layout — changes must be mirrored

The same extension is maintained as **near-duplicate copies**, one per supported GNOME-shell version range, under:

```
extension/gnome_46-51/shamsi-calendar@gnome.scr.ir/   ← most actively maintained
extension/gnome_45/shamsi-calendar@gnome.scr.ir/
```

- The extension `uuid` is always `shamsi-calendar@gnome.scr.ir` and lives in each `metadata.json`.
- Both remaining folders use the `ExtensionPreferences`/`import gi://` GJS API; port changes between them as needed.
- `extension/Versions.txt` tracks per-folder compatibility, last-update dates, and the `version` number set in each `metadata.json` (they differ per folder — keep in sync when bumping).

## Core source files (gnome_46-51 example)

- `extension.js` — shell indicator/button, wiring.
- `calendar.js` (~1.1k lines), `Tarikh.js` (~1.6k) — main logic (calendar + Jalali/Persian date math).
- `prefs.js` (~1.5k) — Libadwaita (`gi://Adw`) preferences dialog.
- `PrayTimes.js`, `cities.js` — prayer time calc + Iranian city/coordinates data (large static data).
- `Events.js` + `events/*.js` — holiday/event data (Persian, Islamic, Gregorian, old-Persian).
- `schemas/org.gnome.shell.extensions.shamsi-calendar.gschema.xml` — all settings keys (settings-schema id `org.gnome.shell.extensions.shamsi-calendar`).
- `sound.js`, `sounds/*.ogg` — Azan playback.
- `systemCalendar.js` + `events/systemEvents.js` — read-only events from the system calendar via the `org.gnome.Shell.CalendarServer` D-Bus service (shares its time range with the shell's own date menu).
- `events/personalEvents.js` — personal events stored in the `personal-events` (`as`) key as `M/D title` (yearly) or `Y/M/D title` (once); added from the popup's events tab, listed/deleted/exported (.ics) in prefs. gnome_45 has no prefs UI for these (edit via dconf).

## Build / install / test loop (no package.json, no build system)

- No unit tests, linter, typechecker, or CI. Verification is manual against a live gnome-shell. `TODO` (root) is an empty placeholder — not a build task def.
- After editing the gschema XML you **must** recompile the schema or runtime reads will fail: run `glib-compile-schemas ./extension/<version-dir>/shamsi-calendar@gnome.scr.ir/schemas/` (see `DeveloperTools.txt`).
- Install for testing: `./install.sh` — auto-detects your GNOME version via `gnome-shell --version`, copies the matching folder to `~/.local/share/gnome-shell/extensions/shamsi-calendar@gnome.scr.ir/`, installs bundled fonts (Vazirmatn) to `~/.local/share/fonts/shamsiCalendarFonts/`, and compiles the schema. Then it (re)enables the extension; on a first install, restart gnome-shell and re-run `./install.sh`.
- Restart gnome-shell to pick changes: Xorg `Alt+F2 → r`; Wayland — full logout/login, or a nested test shell via `dbus-run-session -- gnome-shell --nested --wayland`.
- View errors: `journalctl /usr/bin/gnome-shell | grep 'shamsi-calendar@gnome.scr.ir'`.

## Non-obvious conventions

- UI text, comments, and commit messages are primarily **Persian** (and mixed Persian/English in files). Keep that style; don't "translate to English."
- Commit messages in this repo are dated `YYYY-MM-DD=YYYY/MM/DD` (Gregorian = Shamsi), e.g. `2026-04-25=1405-02-05`.
- The extension is GJS (GNOME's JavaScript). Modern files `import` from `gi://...` and `resource:///org/gnome/shell/...`. There is no bundler — keep plain-relative imports between sibling files.
- `icon.xcf` is the GIMP source of `icon.png`; `extensionInstaller.zip` is a distributable. Not part of app runtime.
- Settings keys changed in `gschema.xml` must also be handled in `prefs.js` and `extension.js` (schema-version key exists for migrations).

## Icons

Use [Lucide](https://lucide.dev) icons wherever possible: SVGs live in `<ext>/icons/<name>.svg` and are loaded with `lucide(name, color)` from `otherFunctions.js` (it recolors `currentColor`, since the shell can't theme non-symbolic SVGs). Only `Adw.PreferencesPage` tab icons (`icon_name` only) still use system symbolic icons.
