# Upstream merge, 2026-11-16: muse-gadget-sdk at aa43f0f

The fork's `herald` branch took its twelfth upstream merge,
taking the nineteen commits between f2c702b and aa43f0f:
the Waveshare 1.54G ePaper PWR paging and reply screens, the
1.54G reply page in GNU Unifont, opt-in software AEC for live
calls, voice-call buffers in PSRAM, optional gadget- node ids
for new setups (stored ids are kept), a latest-reply screen
on the Waveshare 1.75C, a reTerminal Sticky power-test image,
swipe volume control with a fading vertical indicator, two
new gadget skills (Fire TV insignia, Pixoo-64), a source-tree
import fix for file.read/file.write, an emoji-split sizing fix
for held reply text, small muse_apps follow-up fixes, and an
experimental M5Stack AtomS3 board. No security-flagged
commits were in the batch. The merge commit is 68aa14e, on
top of 45299a2. The Furnace mirror clone fast-forwarded the
same range to aa43f0f. This was also the eighth intake under
the estate pattern: niclydon/muse-gadget-sdk-estate advanced
the same range in the same run (merge 3af0208, sync log at
99d9d62; both documented patches re-verified, Patch 1 grep 2
and Patch 2 grep 3).

Live upstream HEAD had moved past the approved target by
intake time, to c3d58c6 (two further commits, #421 and #422).
This merge took only aa43f0f, the approved target, so the
branch stands 2 commits behind live upstream HEAD; that gap
is recorded, not silently closed.

## The merge

THREE conflicts, all resolved as unions keeping both sides:

- esp32/README.md: Herald's Build Herald link line against
  upstream's new swipe-volume paragraph under Boards. Both
  kept, Herald's line first.
- esp32/devices/README.md: Herald's two-line Herald feature
  description ahead of the board table against upstream's
  updated table (which adds the AtomS3 column). Herald's
  description kept, upstream's table taken in full.
- esp32/main/identity.c: Herald's friendly-name BLE override
  (under CONFIG_HOMEHUB_REMOTE_MANAGEMENT) against upstream's
  new legacy node-id initialisation for the gadget- node-id
  change. Both kept: upstream sets s_legacy_node_id and calls
  identity_refresh_node_id() first, then Herald's conditional
  still governs whether the BLE name is the friendly name or
  the default MuseGadget- name below it.

Everything else auto-merged. A git grep verifies no conflict
markers remain anywhere in the tree at 68aa14e.

## Standing decisions, verified after the merge

Herald's `ble_central.c/.h` are byte-identical to the
pre-merge branch (empty diff against 45299a2) and
`ble_central.c` appears exactly once in
`esp32/main/CMakeLists.txt` (line 76), under Herald's
`CONFIG_HOMEHUB_BLE_CENTRAL` conditional (line 75).
herald_lan.c/.h are also unchanged against the pre-merge
branch. The app.c dispatch union is intact: Herald's six
`ble.*` names (scan, connect, discover, read, write,
disconnect, lines 2008-2010) are handled first by
`ble_central_command` (line 2011) under
`CONFIG_HOMEHUB_BLE_CENTRAL` (line 2007), then upstream's
`ble_commands_handles`/`ble_commands_handle` (lines
2044-2045) serves its extra names, and the early BLE-stack
guard keeps the union form `(CONFIG_MUSE_ENABLED &&
CONFIG_SPIRAM && !CONFIG_MUSE_BOARD_CROWPANEL_ADVANCE_43)
|| CONFIG_HOMEHUB_BLE_CENTRAL` (line 3009). Herald's OTA
customizations are intact: the added/removed line set of
the merged ota.c diff against upstream aa43f0f is identical
to the pre-merge diff against f2c702b, i.e. exactly Herald's
pre-existing changes (the esp_heap_caps include, the
ota_start heap log line, and the 8192-byte OTA task stack);
ota.h has no diff against upstream. Our CMake arrangements
stand in `esp32/main/CMakeLists.txt`: Herald's LAN blocks
(CONFIG_HOMEHUB_LAN_CONTROL at line 79, with the
herald_lan.c append at line 80, and the cert/key block at
lines 196-203) stand ahead of upstream's device_guide
block (lines 204-208), fast_gcm block (line 210 onward)
and ble_coex block (line 222 onward), and
`esp32/tools/board.sh` is unchanged against the pre-merge
branch and keeps Herald's entries (hw678-n16r8-herald,
BOARD_PRIVATE_CONFIG) intact.

## Verification

The Linux workflow was replicated on Furnace against the
merged tree: a Python 3.12 venv, `pip install pytest .` in
`linux/`, then pytest, plus ShellCheck on
`linux/install.sh`. One test was deselected before the run:
tests/test_send_and_wait.py::test_a_stalled_transport_cannot_hold_the_caller_past_its_deadline
hangs indefinitely in this environment; it hangs
identically on pristine upstream (verified Nov 13 on the
mirror clone at 7b302e3, 90 s timeout), and it is the same
hang that stalled the Nov 12 lane's suite for 21 hours.
With it deselected: 1006 passed, 0 failed, 5 skipped in
86.52 s; ShellCheck clean, exit 0. The Nov 14 baseline on
this branch was 981 passed, 0 failed, 5 skipped; the
collected growth matches the estate tree's, and there were
no new failures. The estate tree's run of the same suite in
this intake: 1010 passed, 4 failed (exactly the known
Patch 2 test_playback_flush_* family, the same 4 as
Nov 14), 5 skipped. The esp32/tests host harness was not
re-attempted: it does not complete on Furnace within 1200 s
(Nov 13: 24 passed, no failures, at the cap) and is not a
gate.

ESP32 compile is NOT verified. No ESP-IDF toolchain exists
on Furnace, and GitHub Actions on the niclydon account is
billing-blocked until Dec 1, 2026, so no CI run can stand
in for it. Flash and bench validation belong to the Herald
lane's next bench session. Nothing was flashed.
