# Upstream merge — December 5, 2026

Upstream muse-gadget-sdk d47b574 (Nov 30, 2026 herald base) to
1ed2f5a: 39 commits, 605 files. Headlines: remote OTA updates in a
boot of their own (#605), WG1200 flashing guards (#594), ESP-VoCat
v1.2 board (#590), setup joining an open Wi-Fi network (#600),
Seeed Wio Tracker L2 (#534), M5Stack Stack-Chan (#538), owner-data
wipe gaps on unpair and reset closed (#595), and the pixel avatar
pipeline (avatar_pixel/ plus esp32 pixel tools).

Three conflicted files, all union-resolved:

- esp32/devices/README.md (1 hunk): Herald's two-line description
  kept ahead of upstream's refreshed features table (new columns
  for Stack-Chan, ESP-VoCat, WG1200, OpenGND S1, Wio Tracker L2).
- esp32/main/app.c (1 hunk): a false pairing at config_store_init()
  in app_run. Upstream's owner-reset completion loop lands first
  (its contract is before anything caches credentials or starts
  radios); Herald's remote_preferences_init() follows it. The call
  still appears exactly once, in app_run.
- esp32/tools/muse/board.sh (2 hunks, usage strings only):
  upstream side taken (new `dir` action; new boards l2, stackchan,
  ostb-echoear-2st, esp-vocat-1.2, wg1200, opengnd-sku01), with
  Patch 3's aipi-gadget and s3-18-gadget tokens re-applied. The
  board case entries auto-merged.

Standing decisions verified after the merge: ble_central.c/.h and
herald_lan.c/.h byte-identical to pre-merge; ble_central.c
registered exactly once under CONFIG_HOMEHUB_BLE_CENTRAL;
dispatch order in on_ws_command unchanged (safe_mode_refuses,
show, ble_central, remote_device, then upstream ble_commands);
the BLE guard union appears twice; identity.c keeps Herald's
friendly-name override as the first branch; led_status.c keeps the
no-ring voice_render stub and upstream's bench_cue_yields; ota.c
keeps the owner claim plus Herald's heap log and 8192-byte task
stack; wifi_mgr.c keeps s_successful_joins and upstream's
unpin_bssid; CMake keeps the LAN blocks ahead of device_guide
assembly, fast_gcm and ble_coex sections; board.sh's Herald
entries intact, including hw678-n16r8-herald-ble. Patch 3 (the
Nov 27, 2026 BLE audio variants) intact in both board.sh and the
two -gadget overlays. No conflict markers in the tracked tree.

Gates: linux suite 1,634 passed, 0 failed, 5 skipped, 1
deselected (the standing stalled-transport deselect; Herald
carries no Patch 2, so the playback-flush family does not apply
here). shellcheck on linux/install.sh clean. The esp32/tests host
harness was not attempted (does not complete on Furnace within
1200 s, not a gate, per precedent). ESP32 compilation remains
unverified: no ESP-IDF toolchain on Furnace.
