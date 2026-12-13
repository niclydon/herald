# Upstream merge — December 13, 2026

Upstream muse-gadget-sdk 1ed2f5a (Dec 5, 2026 herald base) to
6a1630e3: 68 commits, 824 files. Headlines: ESP32 requires HTTPS
for Wi-Fi OTA and image downloads (#608), bounded downloads
replace esp_https_ota (#609), open Wi-Fi setup and auth
tightening, owner-data wipe by keep-list on owner change and
first setup with saved Wi-Fi forgotten on every unpair, the
OWE/WPA3 auth fix; Opus BLE audio, LVGL 9.6, CJK call
subtitles, the Waveshare RLCD-4.2 and LilyGO T-Embed CC1101
boards, the WG1200 QEMU boot check, and the xplat/ library move
(portable/ -> xplat/).

Five conflicted files:

- esp32/devices/README.md (2 hunks): union, Herald's description
  lines first, then upstream's refreshed tables (the "Buy"
  column is now "Product page"; new columns include the
  Waveshare S3 RLCD 4.2 and the LilyGO T-Embed CC1101).
- esp32/main/ota.c (1 hunk, includes only): union, Herald's
  esp_heap_caps.h beside upstream's esp_timer.h.
- esp32/main/wifi_mgr.h (1 hunk): union struct, upstream's new
  kinds field kept with Herald's channel field after it in
  wifi_scan_entry_t.
- esp32/main/wifi_mgr.c (1 large hunk): upstream side taken
  entirely (upstream rewrote scan record reading: one-at-a-time
  records, held/kept slots, heard-kinds); Herald's channel fill
  re-applied in the new slot code
  (slots[found].e.channel = r->channel).
- esp32/tools/muse/board.sh (2 hunks, usage strings only):
  upstream side taken (new boards rlcd42, tembed-cc1101), with
  Patch 3's aipi-gadget and s3-18-gadget tokens re-applied.

One non-conflict adaptation: the auto-merge left
esp32/main/remote_device.c, a Herald-only file, calling the old
wifi_mgr_connect signature. Its reconnect call now follows
upstream's new four-argument form, using the same pattern the
merged tree already uses in pipeline_bench.cpp
(password[0] ? WIFI_KNOWN_AUTH_PSK : WIFI_KNOWN_AUTH_OPEN).
remote_device.c is the only consumer of the scan-entry channel
field.

Standing decisions verified after the merge: ble_central.c/.h
and herald_lan.c/.h byte-identical to pre-merge (md5-checked);
ble_central.c registered exactly once under
CONFIG_HOMEHUB_BLE_CENTRAL; dispatch order in app.c unchanged
(safe_mode_refuses gate first, then Herald's show.play/show.stop
and its six ble.* names via ble_central_command, then the
remote led/device/mic/speaker blocks, then upstream
ble_commands last); the BLE guard union appears at both sites;
identity.c keeps Herald's friendly-name override as the first
branch (the file itself changed upstream in this range; the
Herald delta is intact); led_status.c keeps only the no-ring
voice_render stub against upstream; ota.c against upstream is
byte-for-byte the pre-merge Herald delta (esp_heap_caps
include, the ota_start heap log, the 8192-byte task stack) and
ota.h has no diff; wifi_mgr.c keeps s_successful_joins,
s_had_ip and wifi_mgr_reconnect_count beside upstream's
unpin_bssid; CMake keeps herald_lan and the LAN cert/key blocks
ahead of device_guide assembly, fast_gcm and ble_coex;
app_run order unchanged (config_store_init, upstream's
owner-reset completion loop, then remote_preferences_init
exactly once); board.sh's Herald entries intact, including
hw678-n16r8-herald and hw678-n16r8-herald-ble, and Patch 3
intact in board.sh and both -gadget overlays. The linux/ tree
is byte-identical to pristine upstream at 6a1630e3 (Herald
carries neither estate linux patch). No conflict markers in
the tracked tree.

Gates: linux suite 1,904 passed, 46 failed, 5 skipped, 3
deselected. Thirty-five of the failures are verified identical
on pristine upstream at 6a1630e3 (test_terminal_chat 28,
test_service 5, test_install_sh 1, and test_send_and_wait's
bad_wait[None]); the other eleven are audio-timing tests
(test_voice_events 9, test_video_call 1, test_wakeword_cli 1)
that all pass in isolation on this tree (13 passed in 41.65 s)
and are recorded as timing flakes under full-suite host load,
not merge defects. The three deselects are the
test_send_and_wait hangers: the standing stalled-transport test
plus the two queued-wait tests, both verified hanging on
pristine upstream at 6a1630e3 in this environment. shellcheck
on linux/install.sh clean. ESP32 compilation remains
unverified by this lane: no ESP-IDF toolchain on Furnace;
bench validation belongs to the Herald lane.
