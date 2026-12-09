# EyeGuard 1.5.0

A tray-resident Electron desktop app that looks after your eyes while you work:

1. **20-20-20 break reminders** — a backend countdown (20 minutes by default, fully
   configurable) that opens a compact, always-on-top break card offering
   *Start rest* or *Snooze 5 min*.
2. **Guided eye exercises** — five exercises rotate on every rest: figure eight,
   clock face, near/far focus, slow blinking and palming, each with a short
   instruction and an animation. Full-width movement paths for figure eight and
   clock face ensure a healthy range of eye motion. The break card also shows a
   rotating eye-care tip.
3. **System-wide filter** — one frameless, transparent, click-through window per
   connected display, combining a clean, high-contrast amber tint (0–60 %) with a
   subtle software dimmer. Software dimming is flicker-free (no PWM).
4. **Quick profiles** — Office, Reading, Night / Bio, Editing, Gaming / Media and
   Pause / Off, one click each.
5. **Smart break timing** — the break card waits (up to 45 s) for a short pause in
   typing instead of interrupting a sentence.
6. **Natural breaks** — 60 s or more without keyboard or mouse input counts as a
   break and restarts the interval; 5 minutes of inactivity also parks the countdown.
7. **Blink reminder** — an optional, subtle toast every 10 minutes of active work.
8. **Day / night schedule with a smooth transition** — the tint fades over 45 minutes
   before night start and after day start instead of switching abruptly.
9. **Customisable UI accent colours** — five eye-friendly dark-mode palettes
   (Cyan Blue — the factory default, Amber, Mint Green, Soft Lavender, Warm
   Coral) synced across the control panel and break card.
10. **Statistics** — breaks taken, natural breaks, snoozed and skipped, screen time,
    a streak and a 7-day chart. Stored locally for 30 days; nothing leaves the machine.
11. **Five languages** — English, Croatian, German, Italian and French, automatic
    from the OS language or chosen by hand; a compact switch in the header changes
    it in one click, mirrored by the full picker in Preferences.
12. Strict mode, launch at login, global shortcuts and an optional chime.
13. **About dialog** — version, author, a short 20-20-20 description and a compact
    legal section: the proprietary copyright notice plus links to the EULA and the
    Privacy Policy, reachable from the footer and the tray.

> A note on the science: breaks, blinking, ergonomics and comfortable lighting are
> the best-supported ways to reduce digital eye strain. Evidence that blue-light
> filtering by itself reduces strain is weak, so EyeGuard presents the warm filter as
> a comfort feature for the evening, not as protection.

---

## Requirements

- Node.js 18 or newer, npm 9 or newer
- Windows 10/11 (installer and portable build), macOS 12+ or Linux with a compositing
  window manager for development

## Run

```bash
npm install
npm start          # npm run dev opens with developer tools enabled
npm test           # unit tests for the schedule, ramp, statistics and translations
```

`npm run icons` regenerates every raster asset from `tools/generate-icons.js`:
`assets/icon.ico` (16, 24, 32, 48, 64, 128 and 256 px) plus the PNGs the tray and
the non-Windows builds use. The `.ico` matters: handed a single 256 px PNG, Windows
downscales it for the taskbar and the Alt+Tab switcher and sometimes falls back to
the stock Electron mark, which is the icon mismatch this generator fixes.

The same run writes the four Microsoft Store tiles into `assets/appx/` —
`StoreLogo.png` (50×50), `Square44x44Logo.png` (44×44), `Square150x150Logo.png`
(150×150) and `Wide310x150Logo.png` (310×150). `electron-builder` does not derive
APPX tiles from `icon.png`; for the `appx` target it copies `<buildResources>/appx/`
verbatim and substitutes its own placeholder artwork for anything missing. With
`buildResources: "assets"` the expected folder is `assets/appx/`, and
`appx.backgroundColor` (`#12151B`) fills the Start-screen tile with the same tone as
the tile plate.

## Build the Windows installer and the portable app

```bash
npm install
npm run dist
```

Only two artefacts are produced, in `dist/`:

| File | What it is |
| --- | --- |
| `EyeGuard-Setup-1.5.0.exe` | NSIS installer (per-user, lets you pick the folder) |
| `EyeGuard-Portable-1.5.0.exe` | single-file portable app, no installation |

The targets are defined in the `build` section of `package.json` (`nsis` and
`portable`, x64). The version in `package.json` must be valid semver, hence
`1.5.0`. For the portable build, *Start with Windows* registers the real location of
the portable `.exe` (`PORTABLE_EXECUTABLE_FILE`), not its temporary unpack folder.

---

## Project structure

eyeguard/
├── package.json        # manifest, electron-builder config (nsis + portable)
├── main.js             # main process: timer, overlays, tray, schedule, stats, IPC
├── core.js             # pure logic: overlay colour compositing, schedule + ramp
│                       #   maths, statistics (unit tested)
├── i18n.js             # en / hr / de / it / fr strings, shared by main and renderers
├── preload.js          # contextBridge API (no raw ipcRenderer exposure)
├── index.html          # control panel markup
├── styles.css          # dark-first design system with CSS custom accent variables
├── renderer.js         # control panel view layer
├── overlay.html/.css/.js   # click-through filter window (one composited layer)
├── break.html/.css/.js     # break prompt + guided exercise card
├── toast.html/.css/.js     # blink reminder toast
├── assets/             # icon.ico, icon.png, tray.png, trayTemplate*.png,
│                       #   appx/ (the four Microsoft Store tiles)
└── tools/              # generate-icons.js, test-core.js

---

## Architecture

**The main process owns time.** A single 1 Hz `setInterval` in `main.js` is the only
clock. Idle sampling (every 5 s), the schedule (every minute) and the statistics ride
on it. The countdown carries the sub-second remainder between ticks, so timer jitter
can never lose or invent a second. Renderers never compute a countdown; they receive
a complete state snapshot on `state:update` and repaint. Snapshots go only to windows
that are visible, and a panel that was hidden is refreshed the moment it is shown.

**State machine.** `phase` is one of `focus`, `break-prompt`, `rest`.

| Transition | Trigger |
| --- | --- |
| `focus → break-prompt` | countdown reaches zero (after smart timing, see below) |
| `break-prompt → rest` | *Start rest* |
| `break-prompt → focus` | *Snooze* (5 min) or 2 minutes of inactivity — **never in strict mode** |
| `break-prompt → focus` (natural) | the user is away ≥ 60 s when the card is due |
| `rest → focus` | rest countdown ends; a *taken* break is counted |
| `rest → focus` (skipped) | *Skip rest* (not in strict mode); counted as *skipped*, not as a break |
| `focus → paused` | 5 minutes of system idle |
| `paused → focus` | activity resumes; the interval restarts from full and a natural break is counted |

**Smart timing.** When the countdown reaches zero the card is held back while the user
is typing (idle < 3 s), for at most 45 s. If the user is already away (idle ≥ 60 s),
the break is counted as natural and no card is shown.

**Windows.**

| Window | Notes |
| --- | --- |
| Control panel | 820 × 660 px two-column dashboard (minimum width 420 px, which collapses to one column), height derived from the work area (`min(660, 96 %)`) so the whole panel opens fully visible even at 125–150 % Windows scaling; hides on `close` / `minimize`; developer tools only with `--dev` or unpackaged |
| Filter overlays (×N) | created only while the filter is visible, one per display; after switching the filter off they fade out and their renderer processes are destroyed (no idle RAM cost) |
| Break card | resizes 330 → 410 px for the guided exercise, opens on the display under the cursor |
| Blink toast | click-through, non-focusable, destroyed after about 3 s |

**Integrated title bar.** The control panel runs with `titleBarStyle: 'hidden'`, so
the white native caption is gone; the dark header band doubles as the title bar
(`-webkit-app-region: drag`). Windows keeps drawing only the minimise and close
buttons via `titleBarOverlay` (`#141210` / `#a8a29e`, 36 px), floating over a
104 px right-hand gutter that the header reserves so the *Protected* badge never
slides under them. `maximizable: false` keeps the panel at its designed dashboard
size instead of letting it stretch to a full-screen window.
**Esc** parks the panel in the tray — the keyboard twin of *Hide to tray*, skipped
while a dialog is open. The footer *Quit* is a quiet outlined button rather than a
bare link, so the one action that really closes the app is easy to find.

**Two-column dashboard.** From 740 px of window width the card stack becomes a CSS
grid (`grid-template-columns: 1fr 1fr`, 14 px gap): the countdown and *Screen filter*
sit in the left column, *Statistics* and *Preferences* — including *Language* — in the
right one. Both columns are tuned to clear the 660 px design height, so the whole panel
is visible at once on a 1080p or 4K display without vertical scrolling; the footer
stays a single full-width row under both. Below 740 px the stack falls back to the
original single column, so a manually narrowed window still reads top to bottom.

**About and legal notices.** The footer *About* button and the tray's *About
EyeGuard* item open the same modal: a native `<dialog>` (top layer, focus trapped,
inert panel behind it) showing the mark, **EyeGuard v1.5.0**, *by Team Reconnect*, a
one-paragraph description of the 20-20-20 method, and a compact legal block — the
proprietary `Copyright © 2026 Team Reconnect. All rights reserved.` line, the
one-sentence licence summary and two accent-coloured links, *End User License
Agreement (EULA)* and *Privacy Policy*. There is no MIT licence anywhere in the
product; the two documents live in
[`TeamReconnect/EyeGuard-Docs`](https://github.com/TeamReconnect/EyeGuard-Docs).
Clicking a link calls `shell.openExternal` in the main process (the URL is checked
against an exact allowlist first) and opens the default system browser — the
renderer never navigates and no second Electron window is created. The block follows
the active accent colour, the text stays selectable, and **Esc** or *Close* dismisses
the dialog — the global Esc handler skips the window-hide while a dialog is open, so
reading the notices can never park the app by accident. No inline style or script is
involved.

**Icons.** Every visible window is created with `windowIconPath()`: `icon.ico` on
Windows (multi-size, so the shell can pick a crisp bitmap for the taskbar, Alt+Tab
and the title bar) and `icon.png` elsewhere. `electron-builder` uses the same
`.ico` for the installer and the executable.

The two overlay layers (golden amber warmth and subtle contrast-preserving
dimming) are composited into a single rgba colour, so each display paints one
layer instead of two without washing out black text. Density is deliberately
low: the amber tops out at **32 %** (2700 K) and the dimmer is compressed
(60 % dimming paints 27 % black), so the filter reads as a shift in colour
temperature rather than a dense orange film. The dimmer is painted *under* the
tint, so the amber keeps its chroma instead of turning brown-grey. The maths
lives in `core.js` (`compositeOverlay`), shared by the overlay window and the
unit tests.

**Security posture.** `contextIsolation: true`, `nodeIntegration: false`,
`sandbox: true` on every window; strict CSP (`default-src 'none'`) with no inline
script or style; navigation and pop-ups denied; a fixed request/response IPC
surface of 30 channels, each handler clamping and type-checking its arguments,
plus four main-to-renderer pushes (`state:update`, `overlay:update`, `toast:show`,
`ui:open-about`).

---

## Quick profiles

| Profile | Kelvin | Brightness | Behaviour |
| --- | --- | --- | --- |
| Office | 5800 K | 98 % | subtle daytime warmth |
| Reading | 5000 K | 96 % | warm tint with crisp text contrast |
| Night / Bio | 3600 K | 90 % | gentle evening amber, no heavy darkening |
| Editing | 6000 K | 98 % | near-neutral colour accuracy |
| Gaming | 6500 K | 100 % | filter off **and** timer parked |
| Pause / Off | 6500 K | 100 % | filter off, timer keeps running |

**The two scales.** Colour temperature runs 2700 K (Warm) → 6500 K (Cool) and maps
linearly onto a golden amber layer: 6500 K is a 0 % tint, 2700 K is 32 %.
Brightness runs 40 % → 100 % and applies a compressed dimming curve (0 → 27 %) that
avoids muddy grey tones on dark text.

**Profiles remember your edits.** The table is only the factory seed. Each profile's
Kelvin and brightness live in `config.json` under `profiles`, and moving a slider
while a profile is selected writes back into that profile. *Reset presets* restores
the table. Flipping the main filter toggle by hand detaches the selection
(`activeProfile = "custom"`).

**Gaming is a mode, not just a tint.** It removes every overlay window and parks the
countdown, so nothing can interrupt a game or a film. **Pause / Off** is the lighter
option: the tint goes away but breaks keep arriving.

**Reset defaults** restores timer, profiles, schedule, accent colour and preferences
to factory values after confirmation. Statistics and the interface language are kept.

## Auto day / night schedule

When enabled, the profile is re-evaluated every minute. **Day start 07:00** and
**Night start 19:00** by default; daytime maps to **Office**, the rest to
**Night / Bio**. Windows that wrap midnight (day 20:00 → night 06:00) are handled.

With **Smooth transition** on (default), the tint is blended over 45 minutes:

- evening: from 18:15 Office fades to Night / Bio, arriving exactly at 19:00;
- morning: from 07:00 Night / Bio fades back to Office until 07:45.

On a short day the ramps are capped at half the day length so they never overlap. A
manual change (slider, toggle or profile) takes over for the rest of that transition;
the schedule lands exactly on the destination profile at the next boundary. Sliders
moved during a transition are never written into the Night / Office profile. A
transition is not started on top of Gaming, Pause or a hand-disabled filter.

## Languages

EyeGuard ships five complete interfaces. All of them carry the same 172 strings —
control panel, break card, the five exercises, rotating tips, blink toast, tray menu,
accent names, About dialog and the confirm dialogs. The legal notice inside the About
dialog is fully translated too: the copyright line, the licence summary and both link
labels exist in all five languages. The EULA and Privacy Policy documents themselves
stay in English, as they are the legally binding wording.

| Code | Language | Option in Preferences |
| --- | --- | --- |
| `en` | English | English |
| `hr` | Croatian | Hrvatski |
| `de` | German | Deutsch |
| `it` | Italian | Italiano |
| `fr` | French | Français |

**Automatic** matches the OS locale on its language subtag, so `de-DE`, `de-AT` and
`de_CH` all resolve to German, `hr-HR` to Croatian, `it-IT` to Italian, and `fr-FR`
or `fr_CA` to French; anything else falls back to English. A manual choice is stored
in `config.json` (`"language": "de"`) and wins over the locale. *Reset defaults*
deliberately leaves the language untouched.

A language switch is immediate: the panel and the break card re-translate from the
next state snapshot, the tray menu is rebuilt, and a blink toast that is still on
screen is re-rendered in the new language. Labels are kept short enough for the
420 px single-column panel — `tools/test-core.js` fails the build if a button label
grows past its budget.

## Global shortcuts

| Accelerator | Action |
| --- | --- |
| `Ctrl/Cmd + Alt + F` | Toggle the eye filter |
| `Ctrl/Cmd + Alt + B` | Trigger a break immediately |
| `Esc` (panel focused) | Hide the panel to the tray — same as *Hide to tray* |

## Launch at login

*Start with Windows* calls `app.setLoginItemSettings` (per-user `HKCU\…\Run` key, no
administrator rights). On boot the app starts hidden in the tray. Portable builds
register the portable `.exe`'s real path.

---

## Tuning

Constants at the top of `main.js`:

| Constant | Default | Meaning |
| --- | --- | --- |
| `SNOOZE_MINUTES` | `5` | Snooze length |
| `PROMPT_TIMEOUT_MS` | `120000` | Auto-snooze if the card is ignored (off in strict mode) |
| `NATURAL_BREAK_SECONDS` | `60` | Time without input that counts as a natural break |
| `IDLE_THRESHOLD_SECONDS` | `300` | Idle longer than this parks the countdown |
| `AWAY_RESET_SECONDS` | `300` | A sleep / lock this long counts as a real rest |
| `SMART_IDLE_SECONDS` / `SMART_MAX_DEFER_SECONDS` | `3` / `45` | Smart timing pause length and longest delay |
| `BLINK_INTERVAL_SECONDS` | `600` | Blink reminder cadence (active work only) |
| `SCHEDULE_RAMP_MINUTES` | `45` | Length of the smooth day/night transition |
| `HISTORY_DAYS` / `STREAK_MIN_BREAKS` | `30` / `3` | Statistics retention; breaks for a "good" day |
| `BREAK_PROMPT_SIZE` / `BREAK_REST_SIZE` | `470×330` / `470×410` | Break window sizes per phase |

Settings persist to `config.json` under `app.getPath('userData')`
(`%APPDATA%/EyeGuard/config.json` on Windows). Writes are debounced by 350 ms, go
through a temporary file that is renamed over the old one, and keep the previous copy
as `config.json.bak`, which is used if the main file is ever unreadable. Older
configs (including the pre-1.0 `eyeguard-settings.json`) are migrated automatically.

```json
{
  "configVersion": 2,
  "filterEnabled": true,
  "filterKelvin": 3600,
  "filterBrightness": 90,
  "activeProfile": "night",
  "accentColor": "cyan",
  "profiles": { "office": { "kelvin": 5800, "brightness": 98 }, "...": "..." },
  "intervalMinutes": 20,
  "restSeconds": 20,
  "strictMode": false,
  "launchAtLogin": true,
  "autoSchedule": true,
  "scheduleDayStart": "07:00",
  "scheduleNightStart": "19:00",
  "scheduleRamp": true,
  "soundEnabled": false,
  "smartTiming": true,
  "blinkReminder": false,
  "language": "auto",
  "history": {
    "2026-12-07": { "taken": 4, "natural": 1, "snoozed": 2, "skipped": 1, "activeSeconds": 11520 }
  }
}

Platform notes

• Windows — overlays cover the taskbar too; being click-through, the taskbar and
Start menu stay usable. setAppUserModelId keeps notifications attributed correctly.
• macOS — the tray uses a template image so it adapts to light/dark menu bars.
• Linux — transparent always-on-top windows need a compositor; login-item
registration is skipped (add a .desktop file to ~/.config/autostart).
• Multiple displays — every screen gets its own overlay sized from
display.bounds, mixed DPI and rotation included.
• Fullscreen video — the filter sits at the screen-saver level; use the
Gaming / Media profile for colour-critical work — it also parks the timer.

Manual test checklist

1. npm start → panel opens; the ring counts down from the configured interval;
scrolling down keeps the sticky header clean with no text overlap.
2. Click Reading → 5000 K / 96 %, every display warms cleanly with sharp text
contrast. Click Pause / Off → overlay renderers disappear (check the task
manager: no extra EyeGuard processes with the filter off).
3. Drag the temperature slider → the value tracks in Kelvin and is saved to the
selected profile; switch away and back and it returns.
4. Click Gaming → filter off, countdown frozen; pick Reading to resume.
5. Tray → Take a 20 s rest now on a fresh start → the break card opens and the
exercise runs across the full width of the card (for Figure eight and Clock face).
6. Set the interval to 1 minute and keep typing → the card waits for a pause and
appears at the latest 45 s later. Stop typing → it appears at once.
7. Walk away for a minute and come back → the countdown restarts and Natural breaks
goes up by one.
8. Take five breaks → the five exercises rotate; tips change between prompts; static
exercises (Near/far focus, Slow blinking, Palming) remain properly centred.
9. Enable Blink reminder, set the system clock or wait 10 minutes → a small pill
appears at the bottom of the screen and fades away.
10. Enable Auto schedule at 18:40 with night start 19:00 → the transition banner
shows the percentage and the tint is already between Office and Night; drag a
slider → the banner disappears; at 19:00 the profile lands on Night / Bio.
11. Switch Accent colour in Preferences → buttons, sliders, progress rings and
the break card immediately adopt the selected palette and persist across restarts.
12. Switch Language between Automatic, English, Hrvatski, Deutsch, Italiano and
Français → panel, break card, blink toast, tray menu and notifications follow, and
no label overflows its button.
13. Statistics → today's numbers, streak and the 7-day chart update; Skip rest
raises Skipped, not Breaks taken.
14. Portable build: enable Start with Windows and reboot → EyeGuard appears in the
tray only.
15. Reset defaults → confirm → settings and accent colour return to factory;
statistics stay. On a fresh profile the interval reads 20 min and the rest 20 s.
16. The fine print row reads Ctrl+Alt+F filter · Ctrl+Alt+B break and
    EyeGuard v1.5.0 • by Team Reconnect (one row on wide windows, two lines in the
    single-column layout), never clipped.
17. Click About (or Tray → About EyeGuard) → the modal opens with the mark, the
version, the author and the legal block (copyright, licence summary, EULA and
Privacy Policy links); clicking either link opens the default browser, never a new
window; the Close button keeps focus, Esc closes the dialog without hiding the
panel, and a second Esc then hides it to the tray.
18. Launch from a shortcut or the portable exe → the taskbar and the Alt+Tab
switcher show the amber eye, not the stock Electron icon.

Changelog

1.5.0 — author renamed to Team Reconnect; Electron upgraded to 45; Windows build
limited to NSIS setup and portable; added smart break timing, natural-break
detection, five guided exercises (with full-width motion paths for figure eight and
clock face) and rotating tips, blink reminder, smooth day/night transition, UI accent
colour selector (Cyan — the default — Amber, Mint, Lavender, Coral), statistics (30-day history,
streak, 7-day chart) and localisation into English, Croatian, German, Italian and
French. Improved: overlay colour
compositing and preset defaults calibrated for cleaner warmth without muddy grey
contrast loss; fixed sticky header overlap on scroll. Fixed: tray Rest now ran
invisibly before any break card had been opened; Start with Windows did not work
for portable builds; Skip rest was counted as a taken break; config could be
corrupted by a crash during a write; the README disagreed with the real profile values.
Optimised: overlay renderers are freed while the filter is off, the two overlay
layers became one, snapshots go only to visible windows, three timers became one,
and the countdown no longer drifts.

Further 1.5.0 refinements: integrated dark title bar (`titleBarStyle: 'hidden'` +
`titleBarOverlay`, draggable header, 104 px gutter for the window controls) with
`Esc` to hide to the tray and an outlined footer *Quit* button; the panel's opening
height is derived from the screen work area (`min(860, 92 %)`) instead of a fixed
970 px; the filter was recalibrated for a lighter touch (32 % amber ceiling, softer
dimmer, golden-amber spectrum) and the presets reseeded warmer; the factory timer
now follows 20-20-20 exactly (20-minute interval, 20-second rest). A multi-size
`assets/icon.ico` now backs every window icon, so the taskbar and the Alt+Tab
switcher pick a crisp bitmap instead of falling back to the stock Electron mark,
and an About dialog (footer button and tray item) shows the version, the 20-20-20
description and the legal block — proprietary copyright notice, licence summary and
links to the EULA and Privacy Policy — in English, Croatian, German, Italian and
French. The icon generator now also writes the four Microsoft Store tiles to
`assets/appx/` (StoreLogo 50×50, Square44x44Logo, Square150x150Logo, Wide310x150Logo
with a centred mark), `buildResources` points at `assets` so the `appx` target finds
them, and `appx.backgroundColor` (`#12151B`) plus the five `appx.languages` entries
make the Start-screen tile match the dark theme and the Store listing declare every
supported locale.

Cyan dashboard update: the factory accent is now Cyan Blue (`#38BDF8`) — `DEFAULTS`
and *Reset defaults*, `DEFAULT_ACCENT`, both document roots (`data-accent="cyan"`),
the `:root` block of both stylesheets and the unit tests all agree, and Amber keeps
its own `:root[data-accent="amber"]` block so switching back is unchanged. The control
panel is now an 820 × 660 px two-column dashboard (countdown + screen filter on the
left, statistics + preferences on the right) that fits a 1080p or 4K display without
vertical scrolling and collapses to one column below 740 px; the header gained a
compact EN / HR / DE / IT / FR / AUTO language switch beside the *Protected* badge,
synced both ways with the Preferences picker.
