# Upstream merge — December 23, 2026

Upstream muse-gadget-sdk 1ac9c405 (Dec 19, 2026 herald base) to
dfff3ea5: 15 commits, 734 files changed, 128,833 insertions,
2,680 deletions. Headlines: sound.play, which plays an MP3 Muse
saved on the VM (#751); phone-based Wi-Fi setup for the
Waveshare S3-18, off by default (#886); a Wi-Fi scan/reconnect
correctness fix (#888); BLE device-session pictures made
reliable after calls (#761); pairing and update confirms count
only a press that began after the prompt (#638); the repo move
to the meta org (#876, upstream remote updated to
meta/muse-gadget-sdk on this checkout); new boards Waveshare
ESP32-P4-WIFI6-Touch-LCD-4.3 and the Beken BK7258 AI Toy;
dark-by-default theme on OLED panels; upstream moved
ble_commands into xplat/ble_commands; and the Link reader
take-back fix at head dfff3ea5. Live upstream HEAD at merge
close was still dfff3ea5 (Furnace gh, Dec 23, 2026), so this
merge takes the full approved target and nothing past it.

Three conflicted files:

- esp32/devices/README.md (1 hunk): Herald description lines
  and Herald's feature table kept first, then upstream's
  refreshed table (new Waveshare P4 4.3 column, XIAO AMOLED
  columns split out); the Dec 19 upstream table was replaced
  by the new one, not stacked a third time.
- esp32/main/CMakeLists.txt (1 hunk): union. Herald's LAN
  cert/key block (CONFIG_HOMEHUB_LAN_CONTROL) kept whole and
  upstream's new CONFIG_MUSE_WIFI_PORTAL block (wifi_portal
  sources plus wifi_portal.html) added after it, each with its
  own endif.
- esp32/tools/muse/board.sh (2 hunks, usage strings only):
  upstream side taken (new p4lcd43 token kept), with Patch 3's
  aipi-gadget and s3-18-gadget tokens re-applied; aipi-gadget
  grep is 3 in the merged file.

Standing decisions verified after the merge: ble_central.c/.h
and herald_lan.c/.h byte-identical to pre-merge (md5 7740bbf5,
b06e4193, 5bc904d1, 191e21db); ble_central.c registered exactly
once (CMakeLists line 87) under CONFIG_HOMEHUB_BLE_CENTRAL
(line 86); dispatch order in app.c unchanged (safe_mode_refuses
gate first, show.*, then Herald's six ble.* names via
ble_central_command, then the remote led/device/mic/speaker
blocks, then upstream ble_commands last via
ble_commands_handles); the BLE-stack guard union intact at both
sites (app.c 1753 and 1945, as #if !SETUP_STOPS_BLE ||
CONFIG_HOMEHUB_BLE_CENTRAL); identity.c keeps Herald's
friendly-name override as the first branch; ota.c against new
upstream is exactly the pre-merge Herald delta (esp_heap_caps
include at line 232, the ota_start heap log at 800-802, the
8192-byte task stack at 803; upstream had moved its own stack
to 16384 in this batch) and ota.h has no diff; CMake keeps
herald_lan (line 91, conditional at 90) and the LAN cert/key
blocks (294) ahead of the new wifi_portal block (302) and
device_guide assembly (314-318); tools/board.sh Herald entries
intact, including hw678-n16r8-herald and VERSION_ARGS carried
into the IDF array; Patch 3 intact in tools/muse/board.sh and
both -gadget overlays (1 each). The linux/ tree is
byte-identical to pristine upstream at dfff3ea5 (zero files in
git diff against the target; Herald carries neither estate
linux patch: PRIMER_BYTES and the oversized-drop greps are 0).
No conflict markers in the tracked tree.

Gates: linux suite 2,249 passed, 35 failed, 5 skipped, 3
deselected in 283.96 s. Discrimination: the 35 failures are
exactly, node for node, the 35 failures of a discrimination
run of the failing files on the pristine mirror clone at
dfff3ea5 (35 failed there); no extra failures and none
missing, and the estate-only Patch 2 playback-flush failures
do not occur here, as Herald carries no linux patches. The
three deselects are the standing test_send_and_wait hangers
(the stalled-transport test plus the two queued-wait tests).
No pytest process was left alive after the runs. shellcheck
on linux/install.sh clean (rc=0). ESP32 compilation remains
unverified by this lane, same as prior intakes. Nothing was
flashed, and no consumer was re-pinned. The estate repo and
the mirror clone were brought to dfff3ea5 in the same intake
(estate merge 7ad5b641, sync-log tip d1e0cb58; mirror
fast-forwarded, its remote also updated to meta).
