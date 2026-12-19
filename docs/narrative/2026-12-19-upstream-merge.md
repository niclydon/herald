# Upstream merge — December 19, 2026

Upstream muse-gadget-sdk 5e011153 (Dec 16, 2026 herald base) to
1ac9c405: 94 commits, 513 files changed, 47,316 insertions,
3,356 deletions. Headlines: pairing survives interrupted token
refreshes and rotations (ESP32 and Linux); PNG inflate and
avatar canvas reads capped at 512 px; cJSON memory-safety
fixes; minimp3 8 kHz table fix; apps-chat transcript handling
matched to reply-text-v1; #815 private TJpgDec copy for apps;
#822 link reply tracking and apps message-id keys; #803
S3-18 avatar animation resume within limited internal SRAM;
plus upstream's SETUP_STOPS_BLE guard refactor, the
muse_wakeword component requirement, Satellite1 and
reTerminal E1002-daily boards, and board.sh SDK-token masking
in build output. Live upstream had moved past the approved
target by merge time (31cc6f6c, 8 commits past 1ac9c405,
verified via Furnace git fetch); this merge takes 1ac9c405
only, per the approved intake.

Six conflicted files, 9 hunks:

- esp32/devices/README.md (1 hunk): union, Herald's
  description lines first and Herald's feature table kept,
  then upstream's refreshed table (new Feature header column,
  Cardputer v1.1 and Satellite1 columns).
- esp32/main/CMakeLists.txt (2 hunks): union both times.
  GADGET_REQUIRES keeps Herald's esp_https_server, spi_flash
  and esp_psram and gains upstream's muse_wakeword. The voice
  block keeps Herald's HW678 I2S-speaker conditional
  (voice_board_herald.c vs voice_board_select.cmake) and gains
  upstream's wake_word.c append under
  CONFIG_MUSE_WAKEWORD_ENABLE.
- esp32/main/app.c (2 hunks): upstream refactored the
  BLE-stack guards onto a SETUP_STOPS_BLE macro whose
  definition omits Herald's condition; both Herald sites
  resolved as `#if !SETUP_STOPS_BLE ||
  CONFIG_HOMEHUB_BLE_CENTRAL`, semantically identical to
  Herald's pre-merge explicit guard, leaving the macro and
  its other upstream call sites untouched.
- esp32/main/main.c (1 hunk): union, Herald's conditional
  includes (remote_led.h, external_rgb_test_start, speaker.h)
  plus upstream's reset_reason.h.
- esp32/tools/board.sh (1 hunk): upstream's restructured tail
  taken (IDF array, mgst_ token masking, per-action dispatch),
  with Herald's VERSION_ARGS inserted into the IDF array so
  hw678-n16r8-herald and xiao-s3 builds keep -DPROJECT_VER.
- esp32/tools/muse/board.sh (2 hunks, usage strings only):
  upstream side taken (new cardputer-v11 token), with
  Patch 3's aipi-gadget and s3-18-gadget tokens re-applied;
  aipi-gadget grep is 3 in the merged file.

Standing decisions verified after the merge: ble_central.c/.h
and herald_lan.c/.h byte-identical to pre-merge (md5 7740bbf5,
b06e4193, 5bc904d1, 191e21db); ble_central.c registered
exactly once (CMakeLists line 86) under
CONFIG_HOMEHUB_BLE_CENTRAL (line 85); dispatch order in app.c
unchanged (safe_mode_refuses gate first, then Herald's show.*
and its six ble.* names via ble_central_command at lines
5033-5036, then the remote led/device/mic/speaker blocks,
then upstream ble_commands last); the BLE-stack guard union
intact at both sites (app.c 1749 and 1941); identity.c keeps
Herald's friendly-name override as the first branch;
led_status.c keeps only the no-ring voice_render stub against
upstream; ota.c against upstream is byte-for-byte the
pre-merge Herald delta (sorted diff identical; esp_heap_caps
include, the ota_start heap log at line 800, the 8192-byte
task stack at 803) and ota.h has no diff; wifi_mgr.c keeps
s_successful_joins, s_had_ip and wifi_mgr_reconnect_count
beside upstream's fields; CMake keeps herald_lan (line 90,
conditional at 89) and the LAN cert/key blocks (292-293)
ahead of device_guide assembly (303-307), fast_gcm (396) and
ble_coex (417); app_run order unchanged (config_store_init,
the owner-reset completion loop, then remote_preferences_init
exactly once); tools/board.sh Herald entries intact,
including hw678-n16r8-herald, hw678-n16r8-herald-ble,
BOARD_PRIVATE_CONFIG and VERSION_ARGS, and Patch 3 intact in
tools/muse/board.sh and both -gadget overlays (1 each). The
linux/ tree is byte-identical to pristine upstream at
1ac9c405 (zero files in git diff against the target; Herald
carries neither estate linux patch: PRIMER_BYTES and the
oversized-drop greps are 0). No conflict markers in the
tracked tree.

Gates: linux suite 2,242 passed, 42 failed, 5 skipped, 3
deselected in 399.97 s. Discrimination: a run of the failing
files on the pristine mirror clone at 1ac9c405 failed 41 node
ids; 40 of Herald's 42 failures are in that set, and the
remaining 2 (test_command_guard's nested-find bounded-time
test and test_voice_quiet_input's eof-silence[overall]) pass
on isolated re-run on both Herald and pristine trees: timing
flakes under full-suite load, not merge regressions. Several
upstream voice timing tests flip pass/fail between runs on
every tree including pristine. The estate's 4 known Patch 2
test_playback_flush_* failures do not occur here, as Herald
carries no linux patches. The three deselects are the
standing test_send_and_wait hangers (the stalled-transport
test plus the two queued-wait tests). No pytest process was
left alive after the runs. shellcheck on linux/install.sh
clean. ESP32 compilation remains unverified by this lane: no
ESP-IDF toolchain on Furnace; bench validation belongs to
the Herald lane. Nothing was flashed, and no consumer was
re-pinned. The estate repo and the mirror clone were brought
to 1ac9c405 in the same intake (estate merge 6bb1a432,
sync-log tip 48afebac; mirror fast-forwarded).
