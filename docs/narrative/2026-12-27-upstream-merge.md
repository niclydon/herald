# Upstream merge — Dec 27, 2026

Upstream `meta/muse-gadget-sdk` `dfff3ea5` -> `c32fbfae`
(61 commits: the Linux hardening cluster — purge/proxy
validation, BlueZ backup preservation, malformed proxy URL
and RTP/H.264 parsing fixes, rejected-pairing memory, and
the shutdown-retry deadline at head; ESP32 work — AI
Passport voice fixes, S3-18 wake, M5Stack Tab5 / Atom
VoiceS3R / S3 N16R8+INMP441 boards, CrowPanel BLE OOM fix;
web-flasher write verification and verified local backup;
minimp3 update; Garmin Connect skill).

Merge commit `78ea5606` on branch `herald`. Three
conflicted files, each resolved as a union:

- `esp32/devices/README.md` (1 hunk): Herald's description
  lines and Herald's feature table first, then upstream's
  refreshed table (new Atom VoiceS3R and M5Stack Tab5
  columns, S3 N16R8 + INMP441 column); the Dec 23 upstream
  table was replaced, not stacked.
- `esp32/tools/board.sh` (1 hunk): Herald's n16r8-speaker /
  hw678-n16r8-herald / hw678-n16r8-herald-ble entries kept,
  upstream's new esp32-s3-n16r8-inmp441 entry added.
- `esp32/tools/muse/board.sh` (2 hunks, usage strings):
  upstream side taken (voices3r, tab5 tokens kept), Patch 3
  tokens re-applied (`s3-18-gadget`, `aipi-gadget`);
  `aipi-gadget` grep = 3.

`esp32/main/CMakeLists.txt` auto-merged this intake.

Protected files byte-identical pre/post merge (md5):
ble_central.c 7740bbf5, ble_central.h b06e4193,
herald_lan.c 5bc904d1, herald_lan.h 191e21db.

Standing decisions verified: ble_central registered
exactly once in `esp32/main/CMakeLists.txt` (line 87)
under `CONFIG_HOMEHUB_BLE_CENTRAL` (line 86); dispatch
union intact in app.c (safe_mode_refuses gate first,
show.*, Herald's six `ble.*` names -> ble_central_command
at 5216-5219, remote blocks, upstream ble_commands last
via ble_commands_handles at 5252); BLE guard union at both
sites (app.c 1759, 1978); OTA delta vs new upstream is
exactly the pre-merge Herald delta — the ota.c diff is
byte-identical to the dfff3ea5-era delta (esp_heap_caps
include, ota_start heap log, 8192-byte stack against
upstream's 16384), ota.h zero diff; CMake LAN cert/key
block at 294-299 ahead of the wifi_portal block (302) and
device_guide assembly (314-318), herald_lan at line 91;
identity.c friendly-name override intact as first branch;
Patch 3 overlays 1/1; linux/ tree has zero diff vs
pristine upstream at `c32fbfae`. No conflict markers
anywhere. ESP-IDF pin: upstream still pins v6.0.3 at
c32fbfae (workflows/esp32.yml IDF_VERSION), so the
v6.0.3 validate_config gate is untouched.

Gates: linux suite (3 deselected) 2,670 passed, 49
failed, 6 skipped in 1,351.00 s — a first attempt under a
900 s timeout was killed at 73% by Furnace load (load
average 31-43 during these runs, other lanes active) and
re-run with an 1,800 s timeout. The 49 are the 35
failures verified node-for-node identical on pristine
upstream at c32fbfae plus 14 timing-sensitive tests
(executor close bound, service rejection backoff x4,
video_call pacing, voice_events held-PCM/speech-timing
x8): Herald's linux/ tree is byte-identical to pristine
upstream, and a focused re-run of the 14 on the pristine
mirror in the same window failed 13 of 14 (the service
backoff test passed there), so none of the 49 is
attributable to this merge. shellcheck on
linux/install.sh clean (rc=0); board.sh files carry only
upstream's pre-existing shellcheck warnings. No pytest
process left alive after any run. ESP32 compilation is
NOT verified by this lane (no ESP-IDF gate per the
brief), same as prior intakes. Herald's esp32/tests host
harness was not run (does not complete on Furnace within
1,200 s; not a gate).

No flashing. No consumer re-pins.
