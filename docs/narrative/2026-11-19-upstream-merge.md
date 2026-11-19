# Upstream merge, 2026-11-19: muse-gadget-sdk at 08e5980

The fork's herald branch took its next upstream merge, taking
the thirty-eight commits between aa43f0f and 08e5980:
per-network HTTP CONNECT and SOCKS5 proxies on ESP32,
StopWatch motion and vibration capabilities, the M5Stack
TriviaPOD board, ESP-Mosaico camera.capture, a VeSync
purifiers skill, RAM headroom for pairing and Link on the
Waveshare 1.75C and StickS3, and display wake on repeat image
draws. A rejected-token Link fallback was added and dropped
inside the batch, netting to nothing. No security-flagged
commits were in the batch. The merge commit is c1cab56, on
top of 42bd904. The Furnace mirror clone fast-forwarded the
same range to 08e5980. This was also the ninth intake under
the estate pattern: niclydon/muse-gadget-sdk-estate advanced
the same range in the same run (merge 8c09992, sync log at
0930ccb; both documented patches re-verified, Patch 1 grep 2
and Patch 2 grep 3).

Live upstream HEAD had moved past the approved target by
intake time, to e924c05 (two further commits, #452 and
#453). This merge took only 08e5980, the approved target, so
the branch stands 2 commits behind live upstream HEAD; that
gap is recorded, not silently closed.

## The merge

Two conflicts, both resolved as unions keeping both sides:

- esp32/devices/README.md: Herald's two-line Herald feature
  description ahead of the board table against upstream's
  updated table (which adds the TriviaPOD column). Herald's
  description kept, upstream's table taken in full.
- esp32/main/app.c: Herald's BLE-stack guard union
  ((Muse-enabled guard) || CONFIG_HOMEHUB_BLE_CENTRAL)
  against upstream's new exclusion of the Waveshare S3 1.75
  and 1.75C boards from the eager BLE start (they start it
  lazily instead, per #351). Resolved as a union: upstream's
  two board exclusions added inside the Muse side of the
  guard, Herald's || CONFIG_HOMEHUB_BLE_CENTRAL kept.

Everything else auto-merged.

## Standing decisions verified after the merge

Verified line by line, not assumed:

- ble_central kept and registered exactly once:
  esp32/main/ble_central.c/.h and herald_lan.c/.h are
  byte-identical to the pre-merge branch (empty diff vs
  42bd904); ble_central.c appears exactly once in
  esp32/main/CMakeLists.txt, line 76, under the
  CONFIG_HOMEHUB_BLE_CENTRAL conditional at line 75.
- Dispatch union intact: Herald's six ble.* names (scan,
  connect, discover, read, write, disconnect, lines
  2044-2046) are handled first via ble_central_command
  (line 2047) under CONFIG_HOMEHUB_BLE_CENTRAL (line 2043),
  then upstream ble_commands_handles/handle (lines
  2080-2081). The BLE-stack guard at line 3050 keeps the
  union form, now with upstream's 1.75/1.75C exclusions
  inside the Muse side.
- OTA files: the added/removed line set of the merged
  ota.c diff against upstream 08e5980 is identical to the
  pre-merge diff against aa43f0f (sorted +/- lines compared
  directly): exactly Herald's pre-existing customizations,
  the esp_heap_caps include, the ota_start heap log, and
  the 8192-byte OTA task stack (upstream 16384). ota.h has
  no diff against upstream.
- CMake arrangements intact (esp32/main/CMakeLists.txt):
  Herald LAN blocks (CONFIG_HOMEHUB_LAN_CONTROL at line 79
  with the herald_lan.c append at line 80; cert/key block
  lines 197-203) stand ahead of upstream's device_guide
  block (lines 205-209), fast_gcm block (line 211 onward)
  and ble_coex block (line 223 onward). esp32/tools/board.sh
  is unchanged vs pre-merge and keeps Herald's entries
  (hw678-n16r8-herald at lines 48/132-135,
  BOARD_PRIVATE_CONFIG at lines 174-176).
- No conflict markers anywhere: git grep over the tracked
  tree at final HEAD returns none.

## Gates

Linux pytest: 1210 passed, 0 failed, 5 skipped, 1
deselected in 100.05 s. The deselected test is
tests/test_send_and_wait.py::test_a_stalled_transport_cannot_hold_the_caller_past_its_deadline,
which hangs indefinitely in this environment, on pristine
upstream too; it was deselected from the start and no test
process was left alive afterward. ShellCheck on
linux/install.sh: clean, exit 0. The esp32/tests host
harness was not re-attempted: it does not complete on
Furnace within 1200 s and is not a gate.

ESP32 compile is not verified. No ESP-IDF toolchain exists
on Furnace, and GitHub Actions on the niclydon account is
billing-blocked until Dec 1, 2026, so CI cannot run either.
Nothing was flashed.
