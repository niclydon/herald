# Upstream merge — December 16, 2026

Upstream muse-gadget-sdk 6a1630e3 (Dec 13, 2026 herald base) to
5e011153: 18 commits, 135 files changed, 6,796 insertions, 408
deletions. Headlines: security and privacy hardening (blocking
empty-ID traffic, completing the owner-data cleanup on ESP32
and Zephyr setup, holding setup on marker read errors); Seeed
XIAO AMOLED and Indicator board support with the reTerminal
Sticky SSD2677 work; CJK caption fonts made opt-in with new
sdkconfig.muse-cjk overlays; Raspberry Pi Zero W support on the
Linux side; and a run of web-flasher fixes (other-port hint,
board-picker hold while a port is in use, credential masking in
the settings status table). Live upstream had moved past the
approved target by merge time (032cb30c, 45 commits past
5e011153, verified via Furnace gh); this merge takes 5e011153
only, per the approved intake.

Two conflicted files:

- esp32/devices/README.md (1 hunk): union, Herald's description
  lines first and Herald's feature table kept, then upstream's
  refreshed table (new columns: the three Seeed XIAO AMOLED
  sizes).
- esp32/tools/muse/board.sh (2 hunks, usage strings only):
  upstream side taken (new xiao-amoled-205/175/216 tokens), with
  Patch 3's aipi-gadget and s3-18-gadget tokens re-applied;
  aipi-gadget grep is 3 in the merged file.

No non-conflict adaptation was needed: upstream did not touch
wifi_mgr or remote_device in this range.

Standing decisions verified after the merge: ble_central.c/.h
and herald_lan.c/.h byte-identical to pre-merge (md5 7740bbf5,
b06e4193, 5bc904d1, 191e21db); ble_central.c registered exactly
once (CMakeLists line 84) under CONFIG_HOMEHUB_BLE_CENTRAL
(line 83); dispatch order in app.c unchanged (safe_mode_refuses
gate first, then Herald's show.* and its six ble.* names via
ble_central_command, then the remote led/device/mic/speaker
blocks, then upstream ble_commands last); the BLE-stack guard
union intact at both sites (app.c 1678 and 1834); identity.c
keeps Herald's friendly-name override as the first branch;
led_status.c keeps only the no-ring voice_render stub against
upstream; ota.c against upstream is byte-for-byte the pre-merge
Herald delta (sorted diff identical; esp_heap_caps include, the
ota_start heap log at line 800, the 8192-byte task stack at
803) and ota.h has no diff; wifi_mgr.c keeps
s_successful_joins, s_had_ip, wifi_mgr_reconnect_count and the
scan channel fill beside upstream's fields; CMake keeps
herald_lan (lines 87-88) and the LAN cert/key blocks (267-272)
ahead of device_guide assembly (283-286), fast_gcm (370) and
ble_coex (391); app_run order unchanged (config_store_init, the
owner-reset completion loop, then remote_preferences_init
exactly once); tools/board.sh Herald entries intact, including
hw678-n16r8-herald, hw678-n16r8-herald-ble and
BOARD_PRIVATE_CONFIG, and Patch 3 intact in board.sh and both
-gadget overlays (1 each). The linux/ tree is byte-identical to
pristine upstream at 5e011153 (Herald carries neither estate
linux patch: PRIMER_BYTES and the oversized-drop greps are 0).
No conflict markers in the tracked tree.

Gates: linux suite 2,087 passed, 35 failed, 5 skipped, 3
deselected in 324.37 s. All 35 failures are verified identical
on pristine upstream at 5e011153: a discrimination run of the
failing files on the mirror clone at 5e011153 failed exactly
the same 35 node ids (test_terminal_chat 28, test_service 5,
test_install_sh 1, and test_send_and_wait's bad_wait[None]) with
301 passed in the subset. The three deselects are the
test_send_and_wait hangers: the standing stalled-transport test
plus the two queued-wait tests verified hanging on pristine
upstream in this environment at the Dec 13 intake (the file is
unchanged in this range). No pytest process was left alive
after the runs. shellcheck on linux/install.sh clean. ESP32
compilation remains unverified by this lane: no ESP-IDF
toolchain on Furnace; bench validation belongs to the Herald
lane. Nothing was flashed, and no consumer was re-pinned.
