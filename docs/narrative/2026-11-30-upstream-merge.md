# Upstream merge, 2026-11-30: muse-gadget-sdk at d47b574

The fork's herald branch took its next upstream merge, taking
the four commits between 440e06f and d47b574: the ESP32
passcode keypad stop-key flashing fix (#548, dc623a4), the
ESP-Mosaico speaker amp held off through a restart (#550,
c85aff6), phone-avatar clips on the ESP32-S31 with a pack
built into the app (#551, 9471514), and Gentoo/OpenRC
support on Linux (#554, d47b574). 18 files changed,
+620/-47. The merge commit is bc0e905, on top of c937b3c
(the Nov 28 merge narrative correction). The Furnace mirror
clone fast-forwarded the same range to d47b574. This was
also the twelfth intake under the estate pattern:
niclydon/muse-gadget-sdk-estate advanced the same range in
the same run (merge 7ee1785, sync log at 66fb334; estate
Patches 1, 2 and 3 all re-verified).

Live upstream HEAD had moved one commit past the approved
target before the intake ran (11995aa, #553, restart task
stack room, 2026-11-30T08:45:24Z). Per the approval, the
intake stops at d47b574, so this merge leaves the branch
1 behind live upstream HEAD.

## The merge

No conflicts. Everything auto-merged, and the merge stat is
exactly upstream's own 18 files. Within esp32/main, nothing
changed at all: the whole directory is byte-identical to the
pre-merge branch (empty diff vs c937b3c), so none of Herald's
customized files (app.c, CMakeLists.txt, ota.c, wifi_mgr.c,
identity.c, led_status.c, ble_central, herald_lan) were
touched by this merge.

## Standing decisions verified after the merge

Verified line by line, not assumed:

- ble_central kept and registered exactly once:
  esp32/main/ble_central.c/.h and herald_lan.c/.h are
  byte-identical to the pre-merge branch (md5s unchanged:
  ble_central.c 7740bbf5, ble_central.h b06e4193,
  herald_lan.c 5bc904d1, herald_lan.h 191e21db);
  ble_central.c appears exactly once in
  esp32/main/CMakeLists.txt, line 82, under the
  CONFIG_HOMEHUB_BLE_CENTRAL conditional at line 81.
- Dispatch union intact: upstream's SAFE-mode gate first
  (app.c lines 2911-2915), then Herald's show.* (2917), its
  six ble.* names (ble.scan/connect/discover/read/write/
  disconnect, lines 2921-2923) via ble_central_command
  (2924) under the CONFIG_HOMEHUB_BLE_CENTRAL guard at
  2920, then remote_device_command (2937), then upstream
  ble_commands_handles/handle (2957-2958). The BLE-stack
  guard union form stands at lines 1070 and 1201, with the
  setup-complete form (carrying the ||
  CONFIG_HOMEHUB_BLE_CENTRAL) at 4597.
- OTA files: the sorted +/- line set of the merged ota.c
  diff against upstream d47b574 is IDENTICAL to the
  pre-merge diff against 440e06f (compared directly; files
  ~/upstream-sweep-scratch/herald-ota-pre-20261130.txt and
  herald-ota-post-20261130.txt) — exactly Herald's
  pre-existing customizations: the esp_heap_caps include,
  the ota_start heap log, and the 8192-byte OTA task stack
  with its 8 KB comment (upstream 16384 / 16 KB). ota.h has
  no diff against upstream.
- CMake arrangements intact (esp32/main/CMakeLists.txt):
  Herald LAN source block (lines 85-86, herald_lan.c under
  CONFIG_HOMEHUB_LAN_CONTROL) and the cert/key block
  (lines 250-255) stand ahead of upstream's device_guide
  assembly (line 265 onward), fast_gcm section (line 343)
  and ble_coex section (line 364). esp32/tools/board.sh
  keeps Herald's entries (hw678-n16r8-herald lines
  52/143-146, hw678-n16r8-herald-ble lines 53/149-153,
  BOARD_PRIVATE_CONFIG lines 192-194); esp32/tools/muse/
  board.sh keeps the gadget entries (aipi-gadget grep
  returns 3) and both Patch 3 sdkconfig overlays are
  present.
- identity.c unchanged vs pre-merge; the friendly-name
  override (CONFIG_HOMEHUB_FRIENDLY_NAME) remains the
  first branch (line 123), upstream's default name the
  else.
- No conflict markers anywhere: git grep over the tracked
  tree at the merge commit returns none.

## Gates

Linux pytest (the hanging deadline test
tests/test_send_and_wait.py::test_a_stalled_transport_
cannot_hold_the_caller_past_its_deadline deselected from
the start, as in every run since Nov 13; it hangs
identically on pristine upstream in this environment):
run 1: 1478 passed, 7 failed, 5 skipped, 1 deselected,
1491 collected, 158.84 s; run 2: 1479 passed, 6 failed,
5 skipped, 1 deselected, 149.12 s. (Nov 27 baseline:
1468 passed / 1 failed / 1475 collected; collected grew
by 16 with upstream's new Gentoo doctor/install tests,
which pass.) Counts are from the on-disk logs
(~/upstream-sweep-scratch/final-herald-20261130*.log),
re-read directly.

All failures in both runs are in the timing-sensitive
voice families (held-PCM, many-held-fragments, eof/quiet,
fragmented zero keepalive), and none is a merge defect:

- Herald's linux/ tree is byte-identical to pristine
  upstream at d47b574 (empty git diff), so the code under
  test is exactly upstream's; the merge changed no Linux
  code beyond upstream's own Gentoo files.
- The held-PCM failures (4, both runs) fail identically
  on the pristine mirror at d47b574 in isolation
  (4 failed, same node ids).
- many-held-fragments failed both params in run 1 and
  passed both in run 2 on the identical tree; the eof
  family fails on pristine in isolation as well
  (eof_silence [idle]), and its Herald run-2-only member
  flips params between full and isolated runs
  ([True-hold] vs [False-hold]), the timing-flake
  signature. Run 1's eof_silence [overall] passes in
  isolation on Herald.

ShellCheck on linux/install.sh: clean, exit 0. The
esp32/tests host harness was not re-attempted: it does
not complete on Furnace within 1200 s and is not a gate.

## Not verified

ESP32 compile is NOT verified. No ESP-IDF toolchain
exists on Furnace, and GitHub Actions on the niclydon
account is billing-blocked until Dec 1, 2026, so CI
cannot run either. Nothing was substituted for it.
Nothing was flashed, and no consumer was re-pinned.
