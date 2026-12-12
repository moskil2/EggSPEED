# Changelog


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
