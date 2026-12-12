# EggSPEED

<p align="center">
  <img src="LOGO.png" width="180" alt="EggSPEED icon" />
</p>

<p align="center">
  A modern Android app for Bafang BBS01 / BBS02 / BBSHD mid-drive controllers, talking directly to the controller over UART (USB OTG programming cable or a <a href="https://github.com/moskil2/UART-BT-Konwerter">Bluetooth UART bridge</a>, or through an SW102 display running <a href="https://github.com/moskil2/SW102_BAFANG_CUSTOM_FIRMWARE">SW102 custom firmware</a>), now supporting both factory OEM Bafang firmware and <a href="https://github.com/danielnilsson9/bbs-fw">bbs-fw</a>, switchable in Settings.
</p>

<p align="center">
  <a href="https://spotrobotics.app/eggspeed/">Presentation page</a>
  &nbsp;|&nbsp;
  <a href="https://play.google.com/store/apps/details?id=app.spotrobotics.eggspeed">Download</a>
  &nbsp;|&nbsp;
  <a href="https://spotrobotics.app/support/">Support</a>
  &nbsp;|&nbsp;
  <a href="https://spotrobotics.app/eggspeed/EggSPEED_Manual_v0.8.0.pdf">Manual</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=36AEC7tj11M">
    <img src="screenshots/video_eggspeed_demo.jpg" width="480" alt="EggSPEED demo video" />
    <br />▶️ Watch demo video
  </a>
</p>

<table align="center">
  <tr>
    <td><img src="screenshots/11.jpg" width="140" alt="Cockpit with GPS Speed annotation and PROTECT active" /></td>
    <td><img src="screenshots/14.jpg" width="140" alt="Connect screen, not connected, OEM Bafang selected" /></td>
    <td><img src="screenshots/3.jpg" width="140" alt="EggSPEED screenshot 3" /></td>
    <td><img src="screenshots/4.jpg" width="140" alt="EggSPEED screenshot 4" /></td>
    <td><img src="screenshots/5.jpg" width="140" alt="EggSPEED screenshot 5" /></td>
    <td><img src="screenshots/6.jpg" width="140" alt="EggSPEED screenshot 6" /></td>
  </tr>
  <tr>
    <td><img src="screenshots/12.jpg" width="140" alt="Monitoring screen with Power/Current/Voltage/Speed charts" /></td>
    <td><img src="screenshots/13.jpg" width="140" alt="Cockpit in Light theme, Test mode showing extreme values" /></td>
    <td><img src="screenshots/15.jpg" width="140" alt="Battery SAG Measurement screen with quality legend and guided procedure" /></td>
  </tr>
</table>

<h2 align="center">Got an idea, even a wild one? Want something changed or added in the app?</h2>
<p align="center">I'd genuinely love to hear it - <a href="https://github.com/moskil2/EggSPEED/issues">open an issue</a> or reach out through the <a href="https://spotrobotics.app/support/">support page</a>.</p>

## Features

### Connection
- USB OTG connection to Bafang BBS01/BBS02/BBSHD controller via a Bafang programming cable, or Bluetooth via a BT-06/HC-06 module on a UART-BT converter ([build notes](https://github.com/moskil2/UART-BT-Konwerter))
- SW102_BT: Bluetooth connection to an SW102 display with SW102_BAF firmware 0.2.8 or newer - the display keeps controlling the bike, the app shows the Cockpit from the display's data, works as a second set of buttons, and reads/writes controller settings through the display. With SW102_BAF 0.3.2 or newer the Cockpit also shows the SW102's ODO, TRIP, average speed, Wh/km and range, and trips saved on the SW102 can be imported
- Connection status states: disconnected / searching / identifying / connected / error, with live status text
- One-tap Connect/Disconnect, with a quick "Go to Cockpit" shortcut once connected
- Automatic reconnect after a dropped connection during riding, with a "Connecting…" badge and a failure indicator after max retries
- Firmware type indicator shown on the Connect screen

### Cockpit (live dashboard)
- Large digital speed readout (km/h or mph) with optional GPS-speed annotation for comparison
- Digital power readout (W)
- Stat tiles: total odometer, resettable Trip distance, current (A), voltage (V, with last-known fallback offline)
- Average speed (moving-time based, resettable) with an explanatory info popup
- Average trip energy usage and short-term "instantaneous" usage in Wh/km, each with an explanatory info popup
- Estimated remaining range, with an explanatory info popup
- 10-level direct assist selector (tap 0-9) plus dedicated -/+ buttons
- Light toggle, brake status indicator, and (bbs-fw only) Normal/Sport mode toggle, with a warning about a conflicting bbs-fw setting
- Battery percentage indicator, colored by charge level, with last-known-% fallback offline
- Controller temperature tile (Tc, bbs-fw only) with warning/alarm color states
- ONLINE/OFFLINE status chip that doubles as a shortcut back to Connect
- PROTECT/SAFE status chip (shown only if PROTECT is enabled)
- Built-in "Test mode" forcing extreme values across the Cockpit layout for visual verification

### Cockpit styles
- Nine Cockpit looks to choose in Settings > Cockpit; Default stays active after install
- Default: the classic digital Cockpit - the only one with High contrast; Light mode and Large digits work on Default and Landscape Classic
- Six analog styles (dark only): Sport Classic, Modern Performance, Technical Instrument, Modern Minimalist, Dark Cockpit and Outdoor
- Modern Minimalist, Dark Cockpit and Outdoor add a speed chart for the current TRIP: the line shows your speed along the trip, the dashed line the TRIP average; it resets together with TRIP
- Two landscape styles for holding the phone horizontally (the app stays in portrait, the Cockpit is drawn sideways): Landscape Classic (digital, light or dark) and Landscape Analog (Sport Classic gauges, dark only)

<table align="center">
  <tr>
    <td><img src="screenshots/cockpit_default.jpg" width="140" alt="Default cockpit style" /></td>
    <td><img src="screenshots/cockpit_sport_classic.jpg" width="140" alt="Sport Classic cockpit style" /></td>
    <td><img src="screenshots/cockpit_modern_performance.jpg" width="140" alt="Modern Performance cockpit style" /></td>
    <td><img src="screenshots/cockpit_technical_instrument.jpg" width="140" alt="Technical Instrument cockpit style" /></td>
  </tr>
  <tr>
    <td><img src="screenshots/cockpit_modern_minimalist.jpg" width="140" alt="Modern Minimalist cockpit style with the trip speed chart" /></td>
    <td><img src="screenshots/cockpit_dark_cockpit.jpg" width="140" alt="Dark Cockpit style with the trip speed chart" /></td>
    <td><img src="screenshots/cockpit_outdoor.jpg" width="140" alt="Outdoor cockpit style with the trip speed chart" /></td>
    <td><img src="screenshots/cockpit_data_graphs.jpg" width="140" alt="Data Graphs cockpit style" /></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td><img src="screenshots/cockpit_landscape_classic.jpg" width="303" alt="Landscape Classic cockpit style, dark" /></td>
    <td><img src="screenshots/cockpit_landscape_classic_light.jpg" width="303" alt="Landscape Classic cockpit style, light" /></td>
  </tr>
  <tr>
    <td><img src="screenshots/cockpit_landscape_analog.jpg" width="303" alt="Landscape Analog cockpit style" /></td>
    <td></td>
  </tr>
</table>

### Trip history
- Every trip you reset in the Cockpit is saved to a history list (newest first, named Trip_<start>_<end>); open a trip to see its distance, trip and moving time, average and max speed, start/end time, energy used (Wh, Wh/km or Wh/mi), average and max power and current, battery at start/end and % used, min/max voltage, and estimated range
- Trips can be deleted manually
- Tap TRIP in the Cockpit to see the current trip with the same details, before it is saved to the history
- Options: start a new trip automatically each time you connect to the controller, and/or after a break in riding longer than a time you choose (1 minute to 24 hours)
- SW102_BT with SW102_BAF 0.3.2 or newer: the Trip tab shows trips from the SW102 instead - "Import from SW102" fetches trips saved on the display (after Trip reset) that are not in the app yet; the trip date can be set by hand

### Controller programming - OEM Bafang firmware
- Full read/write access to the Bafang Configuration Tool blocks: Basic, Pedal/PAS, Throttle, and per-level Assist settings (10 levels)
- Read-only controller identity screen (manufacturer, model, HW/FW version, nominal voltage, max current)
- Every parameter shown as an expandable tile with a plain-language explanation
- Read/Write actions with a human-readable change preview and raw frame dry-run before anything is written, plus progress/result dialogs

### Controller programming - bbs-fw firmware
- Full read/write access to bbs-fw's own config protocol: System tab (Global, Throttle, Pedal Assist, Features, Speed Sensor, Shift Sensor, Miscellaneous) and Assist Levels (2 profiles x 10 levels)
- Read-only firmware/config identity screen, with a warning if the config format version doesn't match
- Same read/write/preview flow as OEM
- Config-format version guard blocking full read/write on mismatch (Cockpit keeps working regardless)

### Firmware switching
- OEM Bafang vs bbs-fw switch in Settings, with an in-app explanation of the difference. EggSPEED speaks both configuration protocols natively, with dedicated bbs-fw screens built to match the field names and layout of bbs-fw's own official Windows configuration tool.
- Menu automatically shows only the screen set relevant to the selected firmware

### Calibration
- Current calibration factor (display-only multiplier, e.g. for shunt-modded/AmpMax controllers) with live before/after preview and reset
- Voltage correction offset with live before/after preview and reset
- Speed calibration factor with live before/after preview and reset

### Battery / energy / range tracking
- User-entered battery profile: cell count, capacity in Ah/Wh (app-side only, never written to the controller)
- Computed voltage thresholds: low-voltage cutoff, nominal voltage, upper charge limit
- SAG measurement suite (opened from the bottom of the Battery tab): passive background estimate calculated continuously from your normal riding, plus an active guided 3-phase test (rest → full load → rest) for a controlled, comparable reading, with a battery-quality badge and persisted last-result history
- Battery capacity calculation: estimates the real capacity from charge cycles (full charge to next charge) using resting voltage and energy used, with cycle history, an estimate with uncertainty range, and one tap to copy it into the capacity field
- Odometer offset field for migrating from another display
- Units toggle (km/h vs mph), app-wide

### Monitoring (charts)
- Time-series charts (0.5s sampling) for Power, Current, Voltage, Speed, with one shared time window for all charts: 2 / 5 / 10 / 30 / 60 min
- Master switch plus per-chart enable toggle
- Combined multi-series chart with per-series show/hide and normalization
- Drag-to-scrub cursor for exact values at any point in history

### Display / AOD / theming
- Dark/Light theme toggle
- High-contrast mode for sunlight readability
- Lock-screen/AOD Cockpit via a "now playing" media-session trick so the screen can actually sleep while riding, requires notification permission
- Optional +/- assist controls on the lock screen, repurposing the previous/next media buttons

### Safety - PROTECT (Anti-COP)
- PROTECT feature toggle (adds a lock button to the Cockpit)
- One-tap activation that silently forces assist to 0 while the UI still looks normal/interactive, so it looks unchanged at a glance
- SAFE indicator; unlocking only possible from the Service screen (no cockpit-side escape hatch, by design)
- Optional PIN gate restricting access to the Service screen

### STREET/RACE (OEM Bafang only)
Both firmwares have a two-profile feature: STREET/RACE on OEM Bafang, Normal/Sport on bbs-fw (next section).
- Second, independent set of 10 assist levels (RACE) alongside the default one (STREET)
- Toggle on the Cockpit switches between them on the fly, reprogramming the controller (factory OEM firmware has no such feature of its own, so EggSPEED provides it)
- Enable/disable in the Assist Levels tab

### Normal/Sport (bbs-fw only)
The bbs-fw counterpart of STREET/RACE - built into the firmware itself, so nothing is reprogrammed when you switch.
- Two independent sets of 10 assist levels (Normal and Sport), stored in the controller and edited in the Assist Levels tab
- Toggle on the Cockpit switches between Normal and Sport on the fly
- Warning on the Cockpit if the bbs-fw setting that gives the Lights button the same job is active

### Temperature control (bbs-fw only)
- Toggle to show/hide the controller-temperature (Tc) tile on the Cockpit
- Configurable Warning and Alarm thresholds (color/blink/sound)
- Read-only display of the firmware's own temperature-sensor mode

### Diagnostics
- "All in View" - consolidated read-only listing of every current parameter, with clipboard copy
- Full register scanner (0x00-0xFF) with run history and clipboard export
- Test mode toggle (same as Cockpit)
- Controller hardware-error detection (opt-in, off by default) - decodes the Bafang STATUS register into named error codes, shows a warning icon on the Cockpit when a fault is active, tapping it jumps straight to Diagnostics
- Collapsible reference list of all known controller error codes and their descriptions
- Communication log (off by default) - records a few minutes of controller data exchange to a file you can send by e-mail; technical data only, no GPS and no personal data

### Profiles
- Save/load/delete named configuration presets, locally in the app - loading is blocked with a clear error if the profile's firmware doesn't match the one currently selected, instead of silently writing into the wrong fields
- Export config to a `.ini` file (via file picker) and import with preview

### Bluetooth remote button control
- Map Vol+/Vol- from a Bluetooth media remote to assist level, light, PROTECT, or STREET/RACE
- Works identically on OEM Bafang and bbs-fw
- Play/Pause/Next/Previous aren't mappable - Android always routes them to the phone's default audio app instead of EggSPEED

### Settings
- Firmware type switch (see above)
- Connection type: USB OTG Wire, Bluetooth (pick the paired module from a list; the Bluetooth permission is requested only when Bluetooth is chosen) or SW102_BT (search for the SW102 display and pick it from a list, no pairing needed)
- Fast Cockpit refresh toggle (experimental, shorter telemetry polling)
- GPS Speed toggle (phone-GPS speed annotation on Cockpit, location permission requested on enable)
- Units toggle (km/h/mph)
- Odometer offset
- App language selector (19 languages: Polish, English, German, French, Spanish, Portuguese, Italian, Dutch, Swedish, Czech, Slovak, Danish, Russian, Norwegian, Estonian, Latvian, Japanese, Finnish, Hungarian)

### About
- App version, build stamp
- Links: rate on Google Play, check for updates, website, GitHub, email contact, support form
- Privacy Policy and Terms of Service

### BBS-FW screens

<table align="center">
  <tr>
    <td><img src="screenshots/7.jpg" width="140" alt="Settings screen with the OEM Bafang / BBS-FW firmware switch" /></td>
    <td><img src="screenshots/8.jpg" width="140" alt="BBS-FW System screen, Global and Throttle settings" /></td>
    <td><img src="screenshots/9.jpg" width="140" alt="BBS-FW System screen, Features and Speed Sensor settings" /></td>
    <td><img src="screenshots/10.jpg" width="140" alt="BBS-FW Assist Levels screen, Standard/Sport pages" /></td>
    <td><img src="screenshots/16.jpg" width="140" alt="Cockpit with the bbs-fw Tc temperature tile" /></td>
    <td><img src="screenshots/17.jpg" width="140" alt="BBS-FW Temperature control screen" /></td>
  </tr>
</table>

## Download

EggSPEED is available now on Google Play - **[get it here](https://play.google.com/store/apps/details?id=app.spotrobotics.eggspeed)**. The latest version is always available there, and the app updates itself through Google Play like any other app.

## What do you need to use EggSPEED

A standard Bafang BBS USB programming cable (OTG) - you can get one
[here](https://fasterbikes.eu/en/shop/accessories/cables/bafang-bbs-usb-programming-cable/),
or use one of the cheap Chinese equivalents, which work just as well.

Or, instead of the cable, a Bluetooth UART bridge: a BT-06/HC-06 module set to 1200 baud on a small UART-BT converter plugged into the controller's display connector - see the [UART-BT converter repository](https://github.com/moskil2/UART-BT-Konwerter).

Or an SW102 display with SW102_BAF firmware 0.2.8 or newer ([firmware and install guide](https://github.com/moskil2/SW102_BAFANG_CUSTOM_FIRMWARE)) - no cable or extra module needed.

## How to connect the app to your controller

For a step-by-step guide on setting up EggSPEED with your Bafang BBS controller, see:
[Set up Bafang BBS from your phone with EggSPEED](https://fasterbikes.eu/en/set-up-bafang-bbs-from-your-phone-eggspeed/) (fasterbikes.eu)

## Roadmap

- ✅ **Progress: 100%** - Bluetooth remote/button control - Vol+/Vol- map to assist level/light/PROTECT/STREET-RACE (Play/Pause/Next/Previous can't be reliably captured - Android always routes them to the phone's default media app instead)
  <br><img src="screenshots/20.jpg" width="140" alt="Bluetooth handlebar remote/button controller" />

- ✅ **Progress: 100%** - SW102 display support (modified firmware) - EggRider-style features without the EggRider price tag - **[Project repository on GitHub](https://github.com/moskil2/SW102_BAFANG_CUSTOM_FIRMWARE)**
  <br><a href="https://www.youtube.com/watch?v=YrcN-K4wGN4"><img src="screenshots/video_sw102_demo.jpg" width="480" alt="SW102 demo video" /><br />▶️ Watch SW102 demo video</a>
  <br><a href="https://www.youtube.com/watch?v=5AYkMf7aeTs"><img src="screenshots/video_eggspeed_connect.jpg" width="480" alt="SW102 + EggSPEED connection video" /><br />▶️ Watch video: connecting SW102 to EggSPEED</a>
  <br><img src="screenshots/sw102_boot.jpg" height="230" alt="SW102 boot screen" /> <img src="screenshots/sw102_cockpit_a.jpg" height="230" alt="SW102 cockpit screen" /> <img src="screenshots/sw102_data_screen.jpg" height="230" alt="SW102 data screen" /> <img src="screenshots/sw102_menu_top.jpg" height="230" alt="SW102 menu, top level" />

- ✅ **Progress: 100%** - STREET and RACE dual assist-profile modes for OEM Bafang controllers - switch between two full sets of 10 assist levels on the fly, the EggRider Road/Offroad equivalent
  <br><img src="screenshots/21.jpg" width="140" alt="STREET/RACE assist levels screen" />

- ✅ **Progress: 100%** - A Bluetooth module replacing the USB OTG programming cable - full read/write communication over BT, no cable and no plugging the phone into the controller needed (since v0.6.1; tested with OEM Bafang and BBS-FW) - **[Project repository on GitHub](https://github.com/moskil2/UART-BT-Konwerter)**
  <br><img src="screenshots/bt_module.png" width="140" alt="EggSPEED Bluetooth module" />

- ✅ **Progress: 100%** - Added Norwegian, Japanese, Latvian, and Estonian language support (17 languages total)

- ✅ **Progress: 100%** - Selectable cockpit styles - three new looks (Sport Classic, Modern Performance, Technical Instrument) to choose in Settings; the current cockpit stays the default
  <br><img src="screenshots/cockpit_styles.jpg" width="480" alt="Three new cockpit styles: Sport Classic, Modern Performance, Technical Instrument" />

- **Progress: 0%** - Programming CAN-bus controllers via the Varstrom cable
  <br><img src="screenshots/varstrom_can_cable.jpg" width="140" alt="Varstrom USB programming cable for Bafang CAN-bus controllers" />
  <br><sub>Varstrom - <a href="https://www.amazon.co.uk/dp/B0FK2BTS6R">Varstrom CAN-bus programming cable</a></sub>

## Safety model

EggSPEED can read from and write to the controller's configuration - it is no longer read-only, on either firmware. It never flashes firmware, and firmware flashing is not planned at all. On OEM Bafang, commands sent to the controller fall into four categories:

| Command | Bytes | Nature |
|---|---|---|
| Read GEN/BAS/PAS/THR blocks | `0x11 + address` | pure read |
| Telemetry (brake/battery/speed/current) | `0x11 + 0x08/0x11/0x20/0x0A` | pure read |
| Display init / light / assist level | `0x16 0x1A 0xF0/0xF1` / `0x16 0x0B <code> <checksum>` | transient, same as the factory display - doesn't modify persistent memory |
| Write BAS/PAS/THR block | `0x16 + address + data + LRC` | persistent write to controller flash |

On bbs-fw, the protocol is bbs-fw's own (request type `0x01` read / `0x02` write + opcode, same checksum algorithm) - it explicitly rejects the OEM Bafang Configuration Tool's frames, so the two protocols never collide on the wire:

| Command | Bytes | Nature |
|---|---|---|
| Read firmware version / config | `0x01 + 0x01/0x03` | pure read |
| Telemetry (bbs-fw's own display-compat layer, 9 known registers) | `0x11 + 0x08/0x0A/0x11/0x20/0x21/0x22/0x24/0x25/0x31` | pure read |
| Write config | `0x02 + 0xF1 + config bytes + checksum` | persistent write to controller flash, ACK'd by the controller |

Every write goes through two safety layers before anything is sent:
1. **Client-side clamping** - every value is coerced into a conservative, protocol-safe range before the write frame is even built, regardless of where the value came from (bbs-fw ranges are taken directly from the author's own official Windows tool source, including controller-aware current limits: BBSHD 33A / BBS02 30A / TSDZ2 20A).
2. **Controller-side confirmation** - the controller validates the write itself and returns a status code; the app decodes it and surfaces a specific error message instead of a generic failure.

### Core features
- USB OTG connection (Bafang programming cable, UART 1200 baud 8N1; DTR/RTS asserted on OEM only - bbs-fw's own official tool never touches them)
- Bluetooth connection (Bluetooth Classic SPP to a BT-06/HC-06 module on a UART-BT converter, 1200 baud)
- SW102_BT connection (Bluetooth Low Energy to an SW102 display; the display stays the controller's UART master and passes settings reads/writes through)
- Controller identification (OEM: manufacturer, model, HW/FW versions, voltage, max current; bbs-fw: firmware version, config format version, controller type)
- Full configuration read and write: OEM Basic / Pedal Assist / Throttle, or bbs-fw System / Assist Levels
- Live dashboard: speed (wheel RPM × circumference), battery %, power W (estimated on OEM, real ADC reading on bbs-fw), brake
- Display-style controls: assist level 0-9, light, Sport/Normal ride mode toggle (bbs-fw)
- Distance counter (speed integration on the app side)

### What EggSPEED deliberately does NOT do
- Flash firmware (not planned at all)

## Building

EggSPEED is a Kotlin / Jetpack Compose Android app (Gradle project, Android 8.0+ / API 26, phone with USB Host for the cable connection). Release builds are made by the author and distributed through Google Play; parts of the controller-communication code are not published in this repository.

## Architecture

Roughly, from the bottom up:
- **Serial layer** - USB OTG UART (usb-serial-for-android), 1200 baud 8N1; DTR/RTS asserted on OEM only; or Bluetooth Classic SPP (RFCOMM) to a UART-BT bridge, or Bluetooth Low Energy to an SW102 display (settings traffic tunneled through the display) - all behind one transport interface
- **Protocol layer** - pure Kotlin, no Android dependency; one implementation per firmware (OEM Bafang, bbs-fw) sharing the checksum and the telemetry polling loop
- **Profiles** - OEM profiles as `.ini` compatible with the factory Bafang Configuration Tool; bbs-fw profiles as Base64 of the config bytes sent over the wire, tagged with a firmware marker and a config-version check
- **Trip recorder** - saves finished trips to a local history
- **Lock-screen / AOD Cockpit** - media-session based, runs as its own service
- **UI** - Jetpack Compose with custom design tokens; the screen set follows the selected firmware
- **App state** - a single view model holding the connection sequence, display mode and firmware switch

## Known protocol gotchas (relevant to writing)

### OEM Bafang
1. **SMM in the BAS block**: writing SMM=1 as `0x10` is inconsistent with the Bafang standard - the controller expects `SMM*64` in the upper bits. Use `SMM*64 + SMS` when writing.
2. **0xFF sentinel**: DA/SL/WM = "display-controlled" encodes as `0xFF`, other values use offsets (DA-1, SL+14, WM+9).
3. **Wheel diameter**: `WD==12(700C) → 55; WD<12 → (WD+16)*2; WD>12 → (WD+15)*2`.
4. **24V power formula**: `21.7 + 7.7·bat%`.
5. The controller validates writes and returns per-parameter error codes - the app still validates client-side before sending (see Safety model above).

### bbs-fw
1. **Support both config formats, chosen from the controller's reply** - the latest tagged release (`v1.5.0`) uses `CONFIG_VERSION=4` (152 bytes), while `main` (reports itself as `1.5.99`) uses `CONFIG_VERSION=5` (154 bytes, two extra pretension fields right after the lights mode). Both are running on real controllers, so the app takes the version and length from the controller's reply instead of assuming one. Live display telemetry is the same in both.
2. **Don't assert DTR/RTS** - the official `BBSFWTool.exe` never touches them (both stay at the .NET default `false`); forcing them high broke the connection for testers.
3. **Retry the initial identification read** - the official tool resends the firmware-version request every 200ms for up to 120s rather than giving up after one timeout; controllers can be slow to respond on the programming port.
4. **`try_process_bafang_read_request` (bbs-fw's display-compat layer) only implements 9 opcodes** - it silently ignores everything else, including the OEM Configuration Tool's GEN/BAS/PAS/THR block reads (`0x51`-`0x54`) - by design, not a bug.

## Code size

As of v0.8.0: about 29,000 lines of Kotlin across 90 source files, including roughly 1,800 lines of tests.

As of v0.5.8: about 21,000 lines of Kotlin across 70 source files, including roughly 1,400 lines of tests. A large share of the app's lines are inline translations - every user-facing text carries all 19 languages right where it's used.

## Changelog

## v0.8.6 - 2026-12-12 (versionCode 125)
- Data Graphs: new PAS tile between Light and Brake. The assist level is now saved with the charts, so while the slider is used the tile shows the PAS at the line ("--" where there is no data).
- Data Graphs: green "E" button exports the whole recording (up to 3 h) to a CSV file (semicolon between columns, dot as decimal separator) and opens the Android share window. Columns: time, power, current, voltage, speed, Wh/km, PAS and a gap mark.
- Data Graphs: numbers and units in the value tiles are white, with the tile border in the chart color (easier to read in sunlight). Less empty space above the speed and the charts, lower 1m-3h buttons.
- Data Graphs: after this update the charts start empty (new recording format with PAS).

## v0.8.5 - 2026-12-11 (versionCode 124)
- New cockpit style Data Graphs (dark only): digital speed and five live charts - power, current, voltage, speed and Wh/km (ACT, energy per distance). Chart range 1 min, 5 min, 15 min, 30 min, 1 h or 3 h, scales adjust automatically. A slider moves a vertical line across all charts: the value tiles show the values at the line for 5 s, and the line hides after 30 s. No assist level bar, to leave more room for the charts.
- Data Graphs: while this style is selected, the last 3 h of riding are saved in the app and kept after it is closed. Time without a connection is skipped and marked with a thin vertical line. A small blue button resets the charts (with confirmation).

## v0.8.4 - 2026-12-04 (versionCode 123)
- SW102_BT with SW102_BAF firmware 0.3.2 or newer: the Cockpit shows ODO, TRIP, AVG and ACT Wh/km, range and average speed calculated by the SW102 (as on its screen). The app's own odometer, trip, average speed and trip recorder are paused in this mode. TRIP and average speed are reset on the SW102, so their reset icons and Trip Options are hidden.
- SW102_BT: tap TRIP in the Cockpit to see the current trip read from the SW102, refreshed every 3 s while the window is open.
- SW102_BT: the Trip tab shows trips from the SW102. "Import from SW102" fetches only trips not yet in the app (a trip is saved on the SW102 after Trip reset on the display), with no limit on the number of stored trips. The SW102 has no clock, so the trip date can be set by hand; the import date is shown next to it. Values the SW102 does not record are shown as "-".
- SW102_BT with older SW102 firmware works as in 0.8.3; the Trip tab shows that trip import needs firmware 0.3.2.

## v0.8.3 - 2026-12-03 (versionCode 122)
- Default cockpit (portrait): tiles, buttons and the active assist level are framed like Landscape Classic.

## v0.8.2 - 2026-12-02 (versionCode 121)
- SW102_BT: Test mode is back in Diagnostics.
- Landscape cockpits: the battery percentage is no longer cut off, and the Cockpit is centered on the screen.

## v0.8.1 - 2026-12-02 (versionCode 120)
- New cockpit styles Landscape Classic and Landscape Analog for holding the phone horizontally - the app stays in portrait, the Cockpit is drawn sideways. Landscape Classic is digital, in all app languages, with Light mode and Large digits; Landscape Analog uses the Sport Classic gauges, dark only.
- Connect: when connected, the green ring has two 90° segments. After tapping Disconnect the screen shows "Disconnecting…" and the button is greyed out until the connection is closed.
- Settings > Connection: a link under each option - a programming cable search on Amazon (USB OTG Wire), the Bluetooth module build guide (Bluetooth), the SW102 firmware (SW102_BT).
- Trip Options: "Auto trip reset after connection to Bafang controller" (was "...to engine").

## v0.8.0 - 2026-11-26 (versionCode 119)
- SW102_BT: Diagnostics is back in the menu with the "Actual errors" tile only - the current error and the list of all error codes with descriptions. The rest of Diagnostics stays hidden in this mode.

## v0.7.9 - 2026-11-26 (versionCode 118)
- SW102_BT: the SW102 shows "PHONE PROGRAMMING" every time a settings screen is opened, not only the first time.
- SW102_BT: saving settings waits longer for the controller's reply (8 s), and the no-reply message mentions the Bluetooth connection instead of the cable.

## v0.7.8 - 2026-11-26 (versionCode 117)
- New connection type "SW102_BT" (Settings > Connection type): connects over Bluetooth to an SW102 display with SW102_BAF firmware 0.2.8 or newer. The SW102 keeps controlling the bike; the app shows the Cockpit from the display's data and works as a second set of buttons (assist level, light, Normal/Sport, STREET/RACE). The controller type (OEM / BBS-FW) is taken from the SW102.
- SW102_BT: controller settings (OEM and BBS-FW) are read and written through the display - the SW102 shows "PHONE PROGRAMMING", plus "SAVING DATA" while saving. Settings are read the first time a settings screen is opened; a green tile shows the read in progress. If the SW102 "Controller" setting does not match the controller, a message is shown and Read/Write stay off.
- SW102_BT: Disconnect only closes the Bluetooth link - light and assist level stay as set on the SW102.
- SW102_BT: STREET/RACE tables are programmed in the SW102 menu; the Assist Levels screen shows the RACE state and table (view only).
- SW102_BT: Fast refresh, PROTECT and Diagnostics are hidden in this mode; tapping the error icon on the Cockpit shows the error description.

## v0.7.5 - 2026-11-18 (versionCode 114)
- Battery: new "Battery capacity calculation" screen (button at the bottom of the Battery tab) - estimates the battery's real capacity from charge cycles. A cycle starts when the Cockpit is opened with a full battery and ends at the next full charge; the charge level is read from the resting voltage. Cycles shallower than 20%, or with riding without the app, are listed but not used. Shows the estimate (Wh ± range, Ah), the cycle history and a "Copy to CAPACITY" button. Off by default.
- Battery SAG Measurement moved from the menu to a button at the bottom of the Battery tab; Back returns to Battery.
- Battery: the yellow info box at the top is collapsed by default - tap to expand.
- Disconnecting no longer resets settings to defaults until the next app start (units, PROTECT, Cockpit options, TRIP options, STREET/RACE, BT button, SAG result, profiles).
- The km/h / mph choice is now saved and kept after restarting the app.

## v0.7.4 - 2026-11-01 (versionCode 113)
- Connect: the Disconnect button now turns off the light and sets the assist level to 0 (sent twice, 1 s apart) before closing the connection - it takes about 2 s. On BBS-FW with Lights, or PASx Light at level x, the light command is skipped because there it switches Normal/Sport.

## v0.7.3 - 2026-10-29 (versionCode 112)
- Bafang Assist Levels (OEM, STREET/RACE on): while RACE is active, the STREET and RACE levels are view-only - switch to STREET on the Cockpit to edit them.
- Battery: new "Total energy used" tile - total Wh and Ah drawn from the battery while the app is connected, kept across restarts, with a small reset button (with confirmation).

## v0.7.2 - 2026-10-19 (versionCode 111)
- New cockpit styles: Modern Minimalist, Dark Cockpit and Outdoor (analog, dark only) with a trip speed chart - speed along the current TRIP, dashed line = TRIP average, resets with TRIP.
- Tap TRIP in the Cockpit to see the current trip (same details as in trip history).
- Settings > Cockpit style: description opens only with the green arrow, tap a preview or name to select, previews in two rows.
- Settings: clearer "Show errors on Cockpit" description; removed a redundant reconnect note in Connection.
- Slimmer top bar - more room for the Cockpit on smaller phones.

## v0.7.0 - 2026-10-17 (versionCode 109)
- Cockpit styles: needles and value arcs now move smoothly between readings instead of stepping.

## v0.6.9 - 2026-10-15 (versionCode 108)
- Cockpit styles: on every Cockpit entry the needles sweep to the end of the scale and back, then settle on the live value.

## v0.6.8 - 2026-10-15 (versionCode 107)
- Cockpit styles: the assist level digit is centered and no longer cut off; the GPS speed block no longer shifts when the number of digits changes.

## v0.6.7 - 2026-10-15 (versionCode 106)
- Cockpit styles: larger speed gauge, GPS speed in two lines, units no longer cut off in Technical Instrument; style previews always visible in Settings.

## v0.6.6 - 2026-10-15 (versionCode 105)
- New: selectable cockpit styles in Settings > Cockpit - Sport Classic, Modern Performance and Technical Instrument (analog gauges, dark only), with previews. The current cockpit stays the default.
- BBS-FW: the mode note under the Cockpit buttons is removed; the explanation stays under Operation Mode Toggle in Assist Levels.
- BBS-FW: the "Hide Normal/Sport button" description is now behind a green arrow, like the other parameters.

## v0.6.5 - 2026-10-15 (versionCode 104)
- ODO is now its own total-distance counter, independent of Trip: resetting Trip no longer changes ODO. The value entered in Settings sets the counter (e.g. when moving from an old display) and it keeps counting from there. After the update ODO continues from the value it showed before.
- Trip, ODO and average speed are saved every 15 seconds while riding, so little is lost if Android closes the app mid-ride.

## v0.6.4 - 2026-10-14 (versionCode 103)
- BBS-FW Assist Levels: every parameter now has a short description behind a green arrow (Type, Variant, Torque Amplification, Max Current, Max Cadence, Max Speed, Enable Throttle, Throttle Overrides, Max Throttle Current, Operation Mode Toggle, Startup Assist Level), based on what the BBS-FW firmware actually does with each value.
- "Hide Normal/Sport button on Cockpit" now uses YES / NO buttons and explains the N/S letter.

## v0.6.3 - 2026-10-14 (versionCode 102)
- BBS-FW: new option "Hide Normal/Sport button on Cockpit" under Operation Mode Toggle. With any setting other than Sport Button the button can be hidden; a blue N or S above the speed unit then shows the current mode.

## v0.6.2 - 2026-10-14 (versionCode 101)
- BBS-FW: the Cockpit Normal/Sport and Light buttons now follow the controller's Operation Mode Toggle setting. Off - Sport stays off and the Normal/Sport button only shows the state. Sport Button - unchanged. Lights Button - the Light button switches Normal/Sport. PAS N + Lights Button - on PAS N the Light button switches Normal/Sport, on other levels it controls the light. Brakes @ Power On - Sport only if the brake is held while the app connects; disconnecting returns to Normal. A short note on the Cockpit and under the setting explains the current behaviour.
- BBS-FW: after saving, the app lists changed settings that take effect only after the controller restarts (current limit, speed limit, low voltage cutoff, wheel size and others) and asks you to switch the bike's power off and on - BBS-FW has no remote restart.
- Bluetooth: connection messages mention the Bluetooth module instead of the cable when Bluetooth is selected.
- Settings > Connection: only the selected Bluetooth module is shown; other paired devices are under "Choose another module". The Bluetooth description is shorter and links to the module build guide.
- About: Privacy policy and Terms of service now mention Bluetooth next to the USB cable; the Contact tile header matches the other tiles.

## v0.6.1 - 2026-10-12 (versionCode 100)
- New: Bluetooth connection. Settings > Connection (now right below Controller firmware) lets you choose USB OTG Wire or Bluetooth; USB OTG stays the default.
- Bluetooth works with a BT-06/HC-06 module on a UART-BT converter set to 1200 baud (build notes: https://github.com/moskil2/UART-BT-Konwerter). Pair the module in the phone's Bluetooth settings first, then pick it from the list in Settings - the app remembers it by address, so the module can have any name. Tested with OEM Bafang firmware.
- The app asks for the Bluetooth permission only when you choose Bluetooth; declining keeps USB OTG.
- OEM Bafang: the Cockpit reads speed the same way as before v0.5.6 again - the reply check added in v0.5.6 now applies to BBS-FW only, as intended.

## v0.5.9 - 2026-10-10 (versionCode 98)
- Connection status messages on the Connect screen are now shown in all 19 languages - previously only Polish and English had their own text and the other languages showed English.
- Calmer, more helpful wording for a few connection messages, e.g. when no connection is made after several attempts the app now suggests checking the cable and power.

## v0.5.8 - 2026-10-08 (versionCode 97)
- BBS-FW: steadier live readings (voltage, battery, current, temperature) - every controller reply is now checked and incomplete data is skipped, so values no longer jump right after connecting.
- BBS-FW: the brake indicator and controller messages now appear once confirmed by the next reading.
- New "Communication log" in Diagnostics (off by default): records a few minutes of data exchanged with the controller and saves it to a file you can send by e-mail, which helps track down unusual readings much faster. Technical data only, no GPS and no personal data.

## v0.5.6 - 2026-10-06 (versionCode 95)
- Changed how BBS-FW controller replies are read, so a late reply to one request can no longer be mistaken for the reply to another (speed readings).
- Wheel size used for speed calculation is now taken from the BBS-FW controller configuration.
- BBS-FW: support for the newer configuration format 5 (read and write).
- Calmer connection status message.
- Added Finnish and Hungarian languages (19 languages in total).

## v0.5.3 - 2026-10-05 (versionCode 92)
- Added Finnish and Hungarian - EggSPEED now speaks 19 languages, switchable anytime from the Language menu.

## v0.5.2 - 2026-09-23 (versionCode 91)
- App authenticity check now works reliably on the newest Android versions (including Android 17) and is prepared for future Google Play signing updates.

## v0.5.1 - 2026-09-21 (versionCode 90)
- Profiles tab: clearer buttons - "Save profile" (blue, full width) with "Import from file" and "Export to file" side by side underneath.

## v0.5.0 - 2026-09-21 (versionCode 89)
- New "Trip" tab (menu, right under Cockpit): every trip you reset in the Cockpit is saved to a history list, newest first, named Trip_<start>_<end>. Open any trip to see its distance, trip time, moving time, average and max speed, start and end time, energy used (Wh and Wh/km or Wh/mi), average and max power, average and max current, battery at start/end and % used, min/max voltage and estimated range. Trips can be deleted manually.
- Trip Options: optionally start a new trip automatically every time you connect to the controller, and/or after a break in riding longer than a time you choose (1 minute to 24 hours).
- The app authenticity check now has a clear title and a friendly explanation, plus technical details with a "Copy details" button that puts them on the clipboard for easy sharing with support.

## v0.4.12 - 2026-09-19 (versionCode 86)
- Lock-screen/AOD display and the Bluetooth button now work for installs from Google Play: their authenticity check now recognizes Google Play's signing certificates.
- When the authenticity check needs attention (writing, lock-screen display, STREET/RACE switching), a clear message is shown instead of the feature silently not working.

## v0.4.11 - 2026-09-16 (versionCode 85)
- Writing settings to the controller now works for all Google Play installs: added Google Play's distribution signing certificate to the accepted ones.

## v0.4.10 - 2026-09-16 (versionCode 84)
- Hotfix: fixed a critical bug where the app crashed every time you tried to write any setting to the controller (Basic, Pedal Assist, Throttle, bbs-fw config) when installed from Google Play - caused by an internal integrity check that didn't recognize Google Play's own signing certificate. Writing now works correctly regardless of install source. If the check ever does fail for a genuinely tampered copy, the app now shows a clear error message instead of crashing.

## v0.4.9 - 2026-09-13 (versionCode 83)
- AOD lock screen: fixed the app's own Next/Previous notification icons losing PAS (assist level) control when the BT button feature was enabled - they were being nulled out along with the external Bluetooth remote's Next/Previous mapping, even though tapping the app's own on-screen icons doesn't have the same routing ambiguity Android has with a real external remote.

## v0.4.8 - 2026-09-13 (versionCode 82)
- Cockpit: nudged the power reading a bit to the right (was sitting slightly off-center).
- STREET/RACE: turning the feature off while RACE is the active profile now blocks with an explanatory message instead of silently auto-switching back to STREET in the background - switch back manually with the existing Cockpit button first.
- Read/Write buttons (all controller programming screens) now show a visible in-progress state (spinner) while reading, instead of no feedback at all until completion - a manual re-read also now times out with an error message after ~8s if the controller never responds, instead of hanging indefinitely.
- Fixed the STREET/RACE switch confirmation on the Cockpit (and the profile-save status message) pushing the rest of the layout down and causing a flicker - both now render as a proper floating overlay that doesn't affect layout.

## v0.4.7-RaceMode - 2026-09-13 (versionCode 81)
- Safer profile saving: "Save current" now does a fresh, verified read of the controller (BAS/PAS/THR for OEM, full config for bbs-fw) right before writing the .ini file, instead of saving whatever the app happened to have cached in memory (which could include unsent edits, a loaded-as-preview profile, or - for OEM with STREET/RACE - the RACE table instead of the normal one).
- Blocks saving with an explanatory message if the controller isn't connected, or (OEM + STREET/RACE) if RACE is the active profile - switch back to STREET first, since saving while on RACE would silently capture RACE's values instead of your normal ones.
- OEM profiles with STREET/RACE enabled now also embed the RACE assist table in a new `[RACE]` section of the .ini file (backward-compatible - ignored by the official Bafang Configuration Tool and by older EggSPEED versions), so loading the profile back restores both STREET and RACE instead of just whichever was active at save time.

## v0.4.6-RaceMode - 2026-09-13 (versionCode 80)
- Fixed the Cockpit resetting to the Connect tab on its own whenever a Bluetooth remote connects or disconnects - the current-tab state wasn't saved across Activity recreation (which a keyboard/navigation-device configuration change, not declared in the manifest, can trigger), so it silently fell back to its default (Connect) instead of staying put. The v0.4.5 touch-only fix for the ONLINE/OFFLINE badge addressed a different, unrelated cause and didn't fix this.
- CLOSE APP now uses `finishAndRemoveTask()` instead of `finishAffinity()`, so the app actually disappears from Android's recent/active apps list instead of lingering there.
- BT button tab: renamed the top toggle from "Bluetooth button support" to "Enable/Disable" and added a permanent (non-collapsible) note that it only works while the controller is connected or Test mode is active in Diagnostics.

## v0.4.5-RaceMode - 2026-09-13 (versionCode 79)
- BT button: dropped Next/Previous mapping and Play/Pause action selection - testing on multiple phones/Android versions showed Android always routes these three to the phone's default audio app, never to EggSPEED, so they can't be made to work reliably. Play/Pause now shows a fixed "Play/Stop" indicator explaining it toggles between EggSPEED and the user's media player instead. Vol+/Vol- (the only reliably working buttons) now default to Assist+/Assist- the first time the feature is enabled, remembering the user's choice after that. Renamed the tile heading from "BT" to "Bluetooth".
- Fixed the Cockpit occasionally jumping to the Connect tab on its own - the ONLINE/OFFLINE badge was reacting to stray keyboard/focus events (e.g. from a flaky Bluetooth remote losing connection), not just touch; it's now touch-only.
- CLOSE APP (hamburger menu) now actually waits for the safety shutdown sequence (assist to 0, light off, disconnect) to finish before killing the app - previously the process could be killed mid-sequence, sometimes leaving assist engaged.
- Renamed "Speed calibration" to "Speed calibration factor" (Calibration tab) for consistency with the current calibration tile; the current-calibration banner now also mentions the AmpMax controller setting alongside shunt mods as a cause of skewed current readings.
- Renamed "Current errors" to "Actual errors" (Diagnostics tab, English only - avoids reading as electrical current) and "Show errors" to "Show errors on Cockpit" (Settings tab) for clarity.

## v0.4.4-RaceMode - 2026-09-13 (versionCode 78)
- BT button: request audio focus so the EggSPEED media session keeps priority over other media apps for Bluetooth remote button events, and register a MediaButtonReceiver so Play/Pause/Next/Previous route to EggSPEED instead of the default music app. Added diagnostic logging around the button/volume callbacks (in-progress, not yet verified on hardware).

## v0.4.3 - 2026-09-12 (versionCode 77)
- Shortened the close-app button label to "Close App" (per language) and constrained its width so long translations wrap instead of stretching the layout.

## v0.4.2 - 2026-09-12 (versionCode 76)
- Moved the close-app button to the top-right corner next to the EggSPEED wordmark; relabeled to "Close Application".

## v0.4.1 - 2026-09-12 (versionCode 75)
- Fixed missing translations for BBS-FW Version/System/Assist Levels screen titles and the app-close button - previously hardcoded in English regardless of language setting.

## v0.4.0 - 2026-09-12 (versionCode 74)
- Added Japanese - 17 languages total.

## v0.3.70 - 2026-09-12 (versionCode 73)
- Added Norwegian, Estonian, and Latvian - 16 languages total.

## v0.3.69-RaceMode - 2026-09-10 (versionCode 72)
- New controller hardware-error checking (opt-in, off by default): decodes the Bafang STATUS register into named error codes (based on bbs-fw's app.h constants) and shows a blinking warning triangle on the Cockpit when a fault is active - tapping it jumps straight to Diagnostics. Enabled via a new "Show errors" toggle in Settings (grouped under a new "Cockpit" section header there).
- Diagnostics: the "Current errors" tile now has a collapsible reference list of all known controller error codes and their descriptions, alongside the live current-error status.
- Settings screen readability pass: bigger section-header and label fonts throughout, Firmware/Units tiles rebuilt on the shared collapsible-tile pattern (title + description behind a green expand arrow, control always visible), Firmware tile gets a red border as a "requires reconnect" cue.
- BT Button, Diagnostics ("Connect to scan registers", "Test mode") and Monitoring: long always-visible descriptions moved behind the same collapsible green-arrow pattern used elsewhere instead of permanently taking up space; Monitoring's explanation banner moved inline next to the master on/off toggle instead of a separate banner at the top.
- Visual consistency fixes across the 4 Diagnostics tiles: identical text padding from the tile edges, and the TEST / "Scan all registers" buttons have their background restored (it was blending into the tile behind them).

## v0.3.63 - 2026-09-01 (versionCode 65)
- Added Danish and Russian - EggSPEED now speaks 13 languages total (Polish, English, German, French, Spanish, Portuguese, Italian, Dutch, Swedish, Czech, Slovak, Danish, Russian), switchable anytime from the Language menu.
- Improved range (RANGE) estimation on the Cockpit: capped how much a single early, low-power chunk of a ride can override the learned historical Wh/km average, fixing unrealistically high range readings (e.g. 500 km) right at the start of a ride.

## v0.3.62 - 2026-08-31 (versionCode 64)
- Fixed a major translation gap: the BBS-FW parameter screens (System, Assist Levels, and the bbs-fw section of "All in View") are now fully translated in all languages - previously only descriptions were translated, but field names/section headers ("Max Current", "Current Ramp", "Start Voltage", "Global", "Pedal Assist", etc.) stayed in English regardless of the app's language setting. Firmware-specific variant names (PAS/Throttle/Cruise, Standard/Sport, On/Off, etc.) are left as-is by design, matching bbs-fw's own official tool.

## v0.3.61 - 2026-08-31 (versionCode 63)
- Language screen: the list now scrolls, fixing languages below Nederlands being unreachable now that there are 11 of them.
- Language screen: tiles are more compact (less vertical padding) so more fit on screen at once, text size unchanged.

## v0.3.60 - 2026-08-31 (versionCode 62)
- Added 9 new languages: German, French, Spanish, Portuguese, Italian, Dutch, Swedish, Czech, and Slovak - EggSPEED now speaks 11 languages total (Polish, English, plus these 9), switchable anytime from the Language menu.

## v0.3.58 - 2026-08-29 (versionCode 60)
- GPS Speed annotation no longer shows a leading zero below 10 (e.g. "0.0" and "9.9", not "00.0"/"09.9") and no longer shifts left/right when crossing the 10 threshold (fixed-width field).
- Settings: "GPS Speed" moved right under "Fast Cockpit refresh".
- Screen/AOD: both toggles ("Show Cockpit on lock screen/AOD" and "+/- controls on lock screen") are now always visible, not just when the first one is on.
- Calibration: all three preview tiles (Current, Voltage, Speed) are now collapsible.
- Cockpit: the main speed readout now supports a 3rd leading digit (up to 199.9) instead of capping at 99.9 - same anchored-to-the-right layout as before.
- Dark theme: removed the gray border around the EggSPEED wordmark on the Cockpit's top bar (light theme keeps it).
- Hamburger menu: added a CLOSE button next to "Menu" at the top - disconnects and fully closes the app.
- About: fixed the "Check for updates" icon rendering as a faint/invisible glyph on some phones (missing emoji variation selector) - now renders as a proper bold icon like the star next to "Rate the app".
- Calibration: "Power after calibration" now uses the pack's maximum voltage (cell count x 4.2V) instead of nominal voltage, matching peak power at a full charge.

## v0.3.57 - 2026-08-29 (versionCode 59)
- New "Speed calibration" (Calibration tab, bottom) - same multiplier approach as the existing current calibration: scales the raw speed reading from the controller before it reaches the Cockpit AND the Monitoring charts (single source of truth, so both stay in sync). Includes a preview tile showing what a fixed 30 km/h (or mph, matching your unit setting) reading would become after calibration.
- New optional "GPS Speed" (Settings, under Application) - shows a small "GPS ##.# KM/H" annotation on the Cockpit, read directly from the phone's own GPS, for comparing against the controller's speed reading. Off by default; location permission is only requested the first time you turn it on. Doesn't push the main speed display down - it overlays the same area.
- Calibration: the "Current preview" and "Voltage preview" tiles are now more compact (less vertical padding), same text size as before.

## v0.3.56 - 2026-08-28 (versionCode 58)
- New optional "Fast Cockpit refresh" toggle (Settings, under the firmware switch, off by default) - shortens the telemetry loop's polling interval so speed/current update smoothly instead of in visible steps (full OEM cycle drops from ~850ms to ~340ms). Off by default and clearly flagged as experimental since some OEM controllers may not keep up with the shorter interval.
- Settings: the OEM Bafang / BBS-FW firmware description is now collapsed by default behind a "What does this mean?" toggle, instead of always taking up space on the screen.
- Cockpit: the -/+ assist buttons are now 20% bigger, making them easier to hit while riding - the Light/Brake tiles shrink by exactly the same amount so the row doesn't get any wider.
- Calibration: the current-calibration explainer banner is now collapsible instead of always fully expanded.

## v0.3.55 - 2026-08-24 (versionCode 57)
- Monitoring and AOD (lock screen) telemetry now run independently of the Cockpit - previously the polling loop against the controller only ran while Cockpit or Calibration was open, so Monitoring charts and the AOD lock-screen widget stayed frozen unless Cockpit had already been opened first in the same session. A new `syncDisplayPolling` in AppViewModel is now the single place starting/stopping the loop, driven by whichever of Cockpit/Monitoring/AOD currently needs it.
- The protocol library gained a `writesEnabled` flag: when the polling loop is running only for Monitoring (no Cockpit/Calibration/AOD open), it reads speed/power/current/voltage etc. without ever sending assist-level/mode/light write commands - safe to leave running while riding under the factory display's own control.
- The telemetry loop now pauses automatically whenever a config read/write screen (Settings, Assist Levels, etc.) is open, since that screen needs the serial bus to itself - a short notice appears under the Read/Write buttons while Monitoring/AOD are paused this way, and both resume on their own once you leave the screen.
- Connection status text now keeps separate PL/EN copies instead of one already-translated string, fixing a stale-language message left over after switching languages mid-session in Settings.
- Monitoring charts: a series that's nearly flat (e.g. voltage over a short window) now draws as a flat line centered in the chart instead of collapsing to the very bottom from an artificial fallback range.
- Connect screen: content now scrolls, the connecting spinner runs slower and keeps spinning while CONNECTED, and vertical spacing was tightened.
- AOD lock-screen widget refresh interval shortened from 1.5s to 1s; small visual polish on the SAG tab title and instructions text.
- (versionCode 52-56 / v0.3.50-v0.3.54 were internal iterations of this same work, not released individually.)

## v0.3.49 - 2026-08-21 (versionCode 51)
- New "SAG" tab (menu, next to Battery) - two battery voltage-sag figures: an "everyday" value calculated continuously in the background from your normal riding (paired open-circuit/loaded voltage samples, smoothed), and a guided calibration procedure (2 min rest → 30s full load → 2 min rest) giving a controlled, comparable measurement with the charge level, test current, and timestamp recorded. Both are simple derived voltage-drop figures, not an engineering-grade resistance measurement.

## v0.3.48 - 2026-08-20 (versionCode 50)
- New "Screen" tab (menu, under Settings) - moved Theme/High contrast here from Settings, plus a new optional "Show Cockpit on lock screen/AOD" feature: speed/power/assist level shown via a "now playing"-style media notification (the only public Android mechanism that lets the screen actually sleep while still showing content) - real battery saving vs. keeping the screen lit. Optional +/- assist controls repurpose the previous/next media buttons (off by default - can conflict with real music/Bluetooth controls). Requires notification permission.

## v0.3.47 - 2026-08-20 (versionCode 49)
- New Light theme (Settings, next to High contrast) - dark stays the default, unchanged look; High contrast now works in both themes
- Menu: added a GitHub link (source code) next to Contact/Website
- Renamed the "Service" tab to "PROTECT" (drawer menu and its own screen)

## v0.3.46 - 2026-08-19 (versionCode 48)
- New "High contrast" toggle in Settings (right after Odometer) - brightens the app's faded gray text (menu items, labels throughout the app, Cockpit) to near-full white for readability in direct sunlight
- Hamburger menu: larger list item font
- Battery voltage tile: the three threshold labels (LBP / Nominal / Upper limit) now render at higher contrast, independent of the new High contrast toggle
- Cockpit: larger text on the Light/Brake/Mode tiles (tile size unchanged)

## v0.3.45 - 2026-08-19 (versionCode 47)
- Fixed speed/current/distance stuck at zero and frequent USB disconnects on OEM Bafang controllers - the telemetry polling loop queried several registers (Normal/Sport mode, real ADC voltage, controller/motor temperature, status/unknown3/moving diagnostics) that OEM firmware doesn't reliably answer; if one didn't respond, the sequential state machine got stuck before ever reaching speed/current. New `extendedRegistersEnabled` flag (mirrors the existing bbs-fw-only `useRealVoltage`) skips those extra registers on OEM, going straight brake -> battery -> speed -> current -> light. bbs-fw unaffected. Confirmed fixed by an affected BBS01 tester.
- New Monitoring tab: live power/current/voltage/speed charts, each independently toggleable, sampled every 0.5s with a 10-minute rolling buffer
- Battery screen: merged the three separate voltage tiles (low voltage cutoff, nominal voltage, upper charge limit) into one expandable "Battery voltage" tile with a color-coded per-threshold explanation
- Connect screen: now shows which firmware is currently selected (OEM Bafang / BBS-FW), active one highlighted green
- Menu: clearer tab names (e.g. "Bafang Assist levels", "BBS-FW System", "BBS-FW Assist Levels"), "All in View" moved to sit right after its matching Assist Levels tab instead of floating separately in the list
- Service tab: reworded the PROTECT feature toggle description
- Cockpit: removed the redundant colored status dot next to the ONLINE/OFFLINE badge (the badge's own color and text already convey connection state)

## v0.3.37 - 2026-08-16 (versionCode 39)
- Battery: fixed "Your battery" showing two near-identical high-voltage rows (bbs-fw's real "Max voltage" register next to the calculated "Upper charge limit") - now three consistently-calculated, expandable tiles in ascending order: Low voltage cutoff (LBP), Nominal voltage, Upper charge limit, each with a green-triangle expandable explanation

## v0.3.36 - 2026-08-16 (versionCode 38)
- Calibration: "Preview" labels split into "Current preview" and "Voltage preview" so it's clear which tile shows what
- Battery: merged the "Nominal/Max voltage" tile into "Your battery", and added a calculated upper charge limit (cell count x 4.2V) next to the existing low voltage cutoff (LBP)
- Service: rewrote the PROTECT explanation banner, and switched the "PROTECT feature" ON/OFF control to the same switch style used by Speed Sensor in Features

## v0.3.35 - 2026-08-15 (versionCode 37)
- Service tab: dropped the "0000" default PIN concept - the tab is simply open until you set your own PIN inside it
- Service tab: rewrote the PROTECT explanation banner, reformatted the "PROTECT feature" tile (text was touching the control) and switched it to a clear ON/OFF button, and the PROTECT status card is now always visible (green "PROTECT is ON" / red "PROTECT is OFF") instead of only appearing while active

## v0.3.34 - 2026-08-15 (versionCode 36)
- New PROTECT anti-robbery button on the Cockpit (both OEM and BBS-FW) - locks assist to 0 for real while the screen keeps responding normally to +/- taps, so it looks unchanged at a glance. Same shape as the ONLINE/OFFLINE badge, top right.
- New "Service" tab (hamburger menu) - PIN-gated (default "0000" = open), the only way to turn PROTECT back off once armed. Also has the master switch for whether the PROTECT button exists on the Cockpit at all, and lets you set your own PIN.

## v0.3.33 - 2026-08-15 (versionCode 35)
- Calibration: the voltage preview now shows something useful offline too - falls back to the last known voltage from before disconnecting, or to an estimate from the nominal pack voltage if there's no history yet (fresh install)

## v0.3.32 - 2026-08-15 (versionCode 34)
- Calibration: the voltage preview tiles ("Voltage read" / "Voltage after correction") now actually update - the screen wasn't starting the telemetry polling loop, so they stayed stuck at 0.0 unless the Cockpit had already been visited first in the same session
- Settings: removed a stray, unrelated footer line ("Saving parameters requires...") that didn't apply to anything on this screen
- Settings: "Connection type" moved out of the Application card into its own tile at the bottom, now showing a USB/Bluetooth switch (Bluetooth not implemented yet - inactive, always USB)

## v0.3.31 - 2026-08-15 (versionCode 33)
- Test mode toggle moved from Settings to the top of the Diagnostics tab
- Cockpit: Tc (controller temperature) tile now left-aligned flush with the Distance tile below it, instead of sitting slightly indented

## v0.3.30 - 2026-08-15 (versionCode 32)
- Protocol/serial layer split out into its own library - no functional changes, test release to confirm the build is still correct after this restructuring

## v0.3.29 - 2026-08-13 (versionCode 31)
- New "Temperature control" tab (bbs-fw only - the motor temperature register, 0x21, always returns 0 on bbs-fw regardless of configuration, so the app deliberately only exposes the controller reading, Tc, instead of showing a second tile that could never show real data)
- Cockpit: new Tc tile (controller temperature), shown/hidden via a toggle in the new tab, positioned on the left side at roughly the power reading's height
- Two configurable thresholds for Tc: "Warning" (lower, highlights the tile orange) and "Alarm" (higher, blinks the tile red and plays a one-time beep - re-arms only after the temperature drops back below the threshold, with its own mute toggle)
- Test mode now also forces Tc to 100°C and the battery indicator to 100%, on top of the values it already forced
- README now embeds the full contents of this changelog at the bottom, so it's visible directly instead of only through a link

## v0.3.26 - 2026-08-11 (versionCode 28)
- **Merged bbs-fw (Daniel Nilsson firmware) support into the main release.** This had been developed and tested separately as OSF test builds (v0.3.18-OSF through v0.3.25-OSF, see below) with an external tester over several rounds of connection, config-version, and UI fixes, and is now considered stable enough to ship - EggSPEED now supports both factory OEM Bafang firmware and bbs-fw from a single app, switchable in Settings
- Drawer menu: "Menu" moved to the very top of the list (kept its normal, un-highlighted look after feedback)
- Settings: firmware description rewritten into two clearly separated paragraphs, with "OEM Bafang" and "BBS-FW" highlighted in green - and the firmware switch option relabeled "bbs-fw" → "BBS-FW"
- Cockpit: nudged the current-power readout 1.5 characters further left
- Carries forward everything from the OSF test track below (BBS-FW Version label, bigger EggSPEED wordmark, red Sport button, green triangle info indicators, expanded test-mode values, full bbs-fw config read/write/profile support, etc.)

## v0.3.25-OSF - 2026-08-11 (versionCode 27)
- Drawer menu: "Menu" now sits at the very top, in a larger, amber-highlighted row to draw attention (rate the app / check for updates live there) - the rest of the menu is unchanged, app still launches on Connect as before
- Renamed the "bbs-fw - Version" drawer entry to "BBS-FW Version"
- Enlarged the EggSPEED wordmark on the Connect screen and in the Cockpit's top bar
- Sport button now turns red (was purple/pink) when active
- Cockpit tiles with a tap-for-details indicator now show a small green triangle instead of the "ⓘ" circle, matching the expand triangle used on programming/config fields
- Test mode (Settings) now also forces Speed (99.9, the display's own 2-digit cap), Power (3000 W), Distance (10000), and Trip (1000), on top of the values it already forced

## v0.3.24-OSF - 2026-08-11 (versionCode 26)
- Battery screen: removed the now-stale opening sentence about low voltage cutoff being sent "only after confirmation" (LBP editing moved to Basic/bbs-fw General a while ago, this screen is read-only) - kept the explanation of why cell count/capacity are needed for range estimation
- Settings: rewrote the firmware description to explain what OEM Bafang actually is (factory firmware, Bafang Configuration Tool protocol), not just what bbs-fw is
- Verified max current per controller (BBSHD 33A/BBS02 30A/TSDZ2 20A) against the official `Configuration.cs` at the exact v1.5.0 tag - matches our code exactly, no change needed
- Diagnostics ("Diagnostyka") register legend now lists all 9 display registers bbs-fw actually implements (fetched from the official `extcom.c` at v1.5.0: Status/Current/Battery/Speed/Unknown1/Range/Calories/Unknown3/Moving) instead of just the 3 EggSPEED itself uses, plus an explanation that bbs-fw does NOT respond to the Bafang Configuration Tool's GEN/BAS/PAS/THR block reads (0x51-0x54) - confirmed those opcodes are defined but never handled in bbs-fw's source, so this is expected behavior, not a bug

## v0.3.23-OSF - 2026-08-11 (versionCode 25)
- Fixed profile save/load for bbs-fw: saving a profile while bbs-fw was selected silently exported stale/default OEM data instead of the actual bbs-fw config (the profile save/load code never knew bbs-fw existed) - added a dedicated bbs-fw profile format (`BbsFwProfileIo`, the same raw config bytes sent to the controller, Base64-encoded, with a CONFIG_VERSION check)
- Loading a profile now checks a firmware marker before applying it and refuses to load an OEM profile while bbs-fw is selected (or vice versa), with a clear message telling you to switch firmware first, instead of silently writing into the wrong fields or doing nothing
- Loading a profile now also shows an error message on failure instead of failing silently, and navigates to the correct screen (System for bbs-fw, Basic for OEM) afterward

## v0.3.22-OSF - 2026-08-11 (versionCode 24)
- "All in View" now shows bbs-fw parameters (categorized like the System screen: Global/Throttle/Pedal Assist/Features/Speed Sensor/Shift Sensor/Miscellaneous, plus both Assist Level profiles) instead of stale OEM Bafang data when bbs-fw firmware is selected - "Copy all" also exports the bbs-fw parameter list
- Tightened the hamburger menu (drawer): reduced vertical padding per item and enlarged the label font (14sp → 15sp) so it reads more comfortably without feeling stretched out
- Renamed "About" to "Menu" and added the Rate-the-app/Check-for-updates Google Play tiles (this landed on the Google Play version in v0.3.10 but hadn't been ported to the bbs-fw branch yet)

## v0.3.21-OSF - 2026-08-11 (versionCode 23)
- bbs-fw Assist Levels screen: Max Current/Max Cadence/Max Speed/Max Throttle Current sliders now show the actual read value (e.g. "45%") next to the label, matching the OEM Assist Levels screen - previously these sliders had no numeric readout at all, making it impossible to tell at a glance whether the app had actually read data from the controller
- Test build for the bbs-fw tester (OSF)

## v0.3.20-OSF - 2026-08-11 (versionCode 22)
- Replaced the "Changes stay local..." banner + floating "Unsaved changes" bar with permanent Read/Write buttons (same as the Google Play version) on ALL editable screens - both OEM (Basic/PAS/Throttle/Assist levels) and bbs-fw (System/Assist Levels) - so testers can manually trigger a re-read and get a clear, visible confirmation that the app is actually reading data from the controller
- Test build for the bbs-fw tester (OSF)

## v0.3.19-OSF - 2026-08-11 (versionCode 21)
- Fixed "Unsupported bbs-fw config version" error on connect for testers on the latest official release (v1.5.0): our config model was built against an UNRELEASED bbs-fw dev branch (CONFIG_VERSION 5, 154 bytes, with "pretension" fields added March 2026) instead of the latest actual release (CONFIG_VERSION 4, 152 bytes) - removed the pretension fields (use_pretension/pretension_speed_cutoff_kph, including their System screen tiles) and reverted CONFIG_VERSION/BYTE_SIZE back to match v1.5.0, the same version as the official BBSFWTool.exe
- Test build for the bbs-fw tester (OSF)

## v0.3.18-OSF - 2026-08-11 (versionCode 20)
- Fixed the bbs-fw "can't connect" issue reported by testers: compared our connection sequence against the exact source of the author's official BBSFWTool.exe (matched via the git commit hash embedded in the exe's version metadata) and found two differences - (1) we forced DTR/RTS high on the USB-serial port, which the official tool never does (both stay at their default false); (2) we sent the initial firmware-identification request once with a 3s timeout, while the official tool resends it every 200ms for up to 120s until the controller responds. Both are now fixed to match: DTR/RTS are only asserted on the OEM path, and bbs-fw identification retries every 200ms for up to 30s before giving up
- Test build for the bbs-fw tester (OSF)

## v0.3.17 - 2026-08-10 (versionCode 19)
- Cockpit: the Sport/Normal mode button is now shown ONLY when bbs-fw is selected as the firmware (unconfirmed on OEM, no evidence the factory firmware supports it) - Light/Brake revert to their normal 56dp height on OEM since the compact 33dp squeeze was only needed to fit a third row (Sport) that no longer exists there
- Test build for the bbs-fw tester (OSF)

## v0.3.16 - 2026-08-10 (versionCode 18)
- Cockpit layout: moved the Sport mode button directly under the Light/Brake row, spanning their combined width, instead of a separate full-width row - Light, Brake, and Sport are now compact enough (33dp each, 4dp gap) that the two stacked rows together are no taller than the −/+ buttons (70dp)

## v0.3.15 - 2026-08-10 (versionCode 17)
- Rebuilt the bbs-fw screens to mirror the tab names, section names, and field layout of the author's official Windows configuration tool (fetched SystemView.xaml, AssistLevelsView.xaml, the Pas/Throttle/Cruise sub-views, AssistLevelViewModel.cs, ConfigurationViewModel.cs, and the wiki page directly) - replaced the General/Pedal/Throttle screens with a single "System" screen (Global/Throttle/Pedal Assist/Features/Speed Sensor/Shift Sensor/Miscellaneous, in his order) and rebuilt "Assist Levels" with the same Operation Mode Page/Type/Variant/Operation Mode Toggle/Startup Assist Level structure
- Assist level "Type" (Motor Disabled/PAS/Throttle/Cruise) and PAS "Variant" (Cadence/Torque/Variable) are now derived from the flags byte with the exact same mutation logic (and side-effect field resets) as the official app, instead of exposing raw flag checkboxes
- Corrected a label: assist_mode_select value 1 ("Standard") is called "Sport Button" in the official app, not "Standard" - this is exactly the scenario our own Cockpit Sport switch covers
- Field descriptions now come from the bbs-fw wiki's Configuration Tool page and the official app's tooltips, translated/paraphrased into PL/EN

## v0.3.14 - 2026-08-10 (versionCode 16)
- Fetched bbs-fw's official Windows configuration tool source (src/tool/Model/Configuration.cs) and compared it against our implementation
- Fixed a real modeling bug: the temperature sensor setting is not a boolean, it's a 4-way choice (Disabled/Controller/Motor/All) - fixed the data model, validation, ViewModel setter, and the bbs-fw General screen (now a 4-option control instead of a toggle)
- Replaced our guessed validation ranges in BbsFwValidation.kt with the author's official ones from Configuration.Validate() - several were wrong (e.g. max battery voltage was capped at 63V, officially it's 1-100V; wheel sensor signals allowed 0-255, officially 1-10; max speed was capped at 100 km/h, officially 180; several fields had no meaningful lower bound)
- Current limit is now controller-aware (BBSHD=33A/BBS02=30A/TSDZ2=20A, per the official app's CTRL_TYPE mapping) instead of a flat 40A cap - the bbs-fw General screen and controller-type display (bbs-fw Version screen) now use it
- Documented the full official-vs-ours comparison in PROTOKOL_BBSFW.md, including a list of features present in the official tool that we don't have (ADC voltage calibration, event log viewer, factory reset, XML profile import/export) - all deliberately out of scope since they belong to a bench-programming workflow, not EggSPEED's role as a display replacement

## v0.3.13 - 2026-08-10 (versionCode 15)
- Fetched bbs-fw's app.c/app.h and confirmed operation_mode (Normal/Sport) is literally the index into assist_levels[profile][level] - the Cockpit's Sport toggle and the "Profile 1/2" assist-levels tab control the exact same firmware state, not two separate things as previously documented
- Confirmed the real intended mechanism: assist_mode_select (already exposed as "Assist Mode Select") can repurpose the display's Lights button to switch Normal/Sport (always, or only at a specific PAS level), or trigger Sport by holding the brake at boot - rewrote its description with the precise, source-confirmed behavior per value
- Renamed the assist-levels profile tabs to "Profile 1 (Normal)/Profile 2 (Sport)" and cross-referenced them with the Cockpit toggle
- Added a Cockpit warning when Assist Mode Select is configured to repurpose the Lights button, since our own Lights toggle sends every polling cycle and can silently override the Sport switch in that configuration
- Documented all of this plus a Cockpit-values audit (temp motor always zero on bbs-fw, temp controller conditional on compile flag, walk-mode speed register substitution) in PROTOKOL_BBSFW.md

## v0.3.12 - 2026-08-10 (versionCode 14)
- Corrected v0.3.11: the Normal/Sport mode command (0x16 0x0C) is confirmed only in bbs-fw source - there's no independent confirmation that the factory Bafang firmware actually supports it. The Cockpit now shows an "experimental on OEM" warning under the toggle when OEM firmware is selected, and code comments were corrected to stop claiming confirmed OEM support

## v0.3.11 - 2026-08-10 (versionCode 13)
- Added a Normal/Sport ride mode toggle to the Cockpit (ephemeral display command 0x16 0x0C, same family as assist level/lights - no flash write) - confirmed only in bbs-fw source (see v0.3.12 correction below)
- Reset to Normal mode on disconnect if Sport was active, mirroring the existing assist-level/lights safety reset

## v0.3.10 - 2026-08-10 (versionCode 12)
- On bbs-fw, the Cockpit now uses the real ADC voltage measurement (register 0x24, which bbs-fw repurposes for this - it's dead on the factory firmware) instead of estimating voltage from the battery percentage; falls back to the % estimate until the first real reading arrives after connecting
- Updated the Calibration tab's copy to reflect that the correction now compensates for ADC drift on bbs-fw, not a percentage-based estimate

## v0.3.9 - 2026-08-10 (versionCode 11)
- Added a firmware switch in Settings: OEM Bafang vs bbs-fw (github.com/danielnilsson9/bbs-fw)
- bbs-fw uses its own configuration protocol (different from the factory Bafang Config Tool) - added a parallel protocol layer (read/write full config, version check) and dedicated screens (Version, General, Pedal (PAS), Throttle, Assist levels) shown only when bbs-fw is selected
- Display mode (Cockpit/Diagnostics telemetry, assist level/lights control) is unaffected - bbs-fw reimplements those registers identically to OEM

## v0.3.8 - 2026-08-08 (versionCode 10)
- Bumped compile/target SDK to Android 16 (API 36), required by Google Play's target API level policy (deadline 2026-08-31)

## v0.3.7 - 2026-08-08 (versionCode 9)
- Enabled native debug symbol packaging for release builds (`ndk.debugSymbolLevel = FULL`), addressing the Play Console "missing debug symbols" warning

## v0.3.6 - 2026-08-08 (versionCode 8)
- Fixed `applicationId` mismatch (`com.bafspeed.app` → `app.spotrobotics.eggspeed`) to match the registered Play Console listing
- Switched release build signing from the debug keystore to a proper release keystore
- About screen now reads the version name and build stamp dynamically from `BuildConfig` instead of a hardcoded string that could silently drift out of sync with the actual build
