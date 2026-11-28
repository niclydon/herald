# Upstream merge, 2026-11-28: muse-gadget-sdk at 440e06f

The fork's herald branch took its next upstream merge, taking
the two commits between a5f809f and 440e06f: codec speed and
memory switches for more MCUs across tinyh264, libvpx_vp8,
lc3fx and libsbc (#540, 2bd7ce9; tinyh264 and libvpx_vp8 move
to xplat/, every new switch off by default), and ESP32 reading
the paired avatar from the Gadget API instead of the daemon
(#521, 440e06f). 231 files changed, +10560/-2191. The merge
commit is 3a3223d, on top of 7f60836 (the BLE audio variants
commit that followed the Nov 27 merge). The Furnace mirror
clone fast-forwarded the same range to 440e06f. This was also
the eleventh intake under the estate pattern:
niclydon/muse-gadget-sdk-estate advanced the same range in
the same run (merge 0bb360a, sync log at 8e36c9a; estate
Patches 1, 2 and 3 all re-verified).

Live upstream HEAD at intake time was 440e06f itself, so
this merge leaves no gap to live upstream HEAD.

## The merge

No conflicts. Everything auto-merged. Within esp32/main, the
only files changed against the pre-merge branch are
upstream's own ten (Kconfig.projbuild, avatar_clip_refs,
avatar_identity, avatar_motion_console, avatar_sync,
noise_control, vm_file_path); none of Herald's customized
files (app.c, CMakeLists.txt, ota.c, wifi_mgr.c, identity.c,
led_status.c, ble_central, herald_lan) changed at all.

## Standing decisions verified after the merge

Verified line by line, not assumed:

- ble_central kept and registered exactly once:
  esp32/main/ble_central.c/.h and herald_lan.c/.h are
  byte-identical to the pre-merge branch (empty diff vs
  7f60836, md5s unchanged); ble_central.c appears exactly
  once in esp32/main/CMakeLists.txt, line 82, under the
  CONFIG_HOMEHUB_BLE_CENTRAL conditional at line 81.
- Dispatch union intact: upstream's SAFE-mode gate first
  (app.c line 2912), then Herald's show.* (2917), its six
  ble.* names (2921-2923) via ble_central_command (2924)
  under the CONFIG_HOMEHUB_BLE_CENTRAL guard at 2920, and
  remote_device_command (2937), all ahead of upstream
  ble_commands_handles/handle (2957-2958). The BLE-stack
  guard union form (CONFIG_MUSE_ENABLED ||
  CONFIG_HOMEHUB_BLE_PERSISTENT ||
  CONFIG_MUSE_GADGET_BLE_AUDIO ||
  CONFIG_HOMEHUB_BLE_CENTRAL) stands at lines 1070 and
  1201, with the setup-complete form at 4597.
- OTA files: the sorted +/- diff of the merged ota.c
  against upstream 440e06f is identical to the pre-merge
  diff against a5f809f (eight lines: the esp_heap_caps
  include, the ota_start heap log, and the 8192-byte OTA
  task stack with its 8 KB comment, against upstream's
  16384 / 16 KB). ota.h has no diff against upstream.
- CMake arrangements intact (esp32/main/CMakeLists.txt):
  Herald LAN source block at lines 85-86 and the cert/key
  block at line 250 stand ahead of upstream's device_guide
  assembly (line 265 onward), fast_gcm section (line 343)
  and ble_coex section (line 364). esp32/tools/board.sh
  keeps Herald's entries (hw678-n16r8-herald at lines
  52/143, hw678-n16r8-herald-ble at 53/149-153,
  BOARD_PRIVATE_CONFIG at 192-194), and
  esp32/tools/muse/board.sh keeps the gadget board
  entries (aipi-gadget grep returns 3, lines 17/43/66);
  the sdkconfig.muse-aipi-gadget and
  sdkconfig.muse-waveshare-s3-18-gadget overlays are
  present.
- identity.c is unchanged against the pre-merge branch;
  the friendly-name override (CONFIG_HOMEHUB_FRIENDLY_NAME)
  remains the first branch, with upstream's default name
  as the else.
- No conflict markers anywhere: git grep over the tracked
  tree at the merge commit returns none.

## Gates

Linux pytest (the hanging deadline test
tests/test_send_and_wait.py::test_a_stalled_transport_cannot_hold_the_caller_past_its_deadline
deselected from the start, as on every intake since Nov 13;
it hangs indefinitely in this environment, on pristine
upstream too): two full runs, 1460 passed / 9 failed and
1458 passed / 11 failed, 5 skipped, 1 deselected each, in
208.90 s and 299.22 s (Nov 27 baseline: 1468 passed / 1
failed in 115.73 s). Every failure in both runs is in the
timing-sensitive families (held-PCM, held-fragment,
wakeword backlog/drain, video pacing, wakeword CLI
preroll), whose counts vary run to run under load (the Nov
13, 2026 record documents the same behaviour); Furnace was
under heavy concurrent load from another lane's pytest
baseline all evening (load average ~11 at its peak, suite
runtimes roughly double the baseline). The failures are
not merge defects, on three independent checks: the
herald linux/ tree is byte-identical before and after this
merge (upstream touched no linux/ files in this range);
the same families failed identically on the pristine
mirror at 440e06f today (an isolated selection failed
7/3 there, matching Herald's tree, and the video pacing
test fails in isolation on both trees); and the remaining
full-run-only failures pass in isolation on Herald
(wakeword_cli preroll, and the held-fragment members
held_fragments_play_as_whole_frames and
held_words_between_frame_boundaries_split_the_reply_where_they_fall). No test
process was left alive after any run. ShellCheck on
linux/install.sh: clean, exit 0. The esp32/tests host
harness was not re-attempted: it does not complete on
Furnace within 1200 s and is not a gate.

ESP32 compile is not verified. No ESP-IDF toolchain exists
on Furnace, and GitHub Actions on the niclydon account is
billing-blocked until Dec 1, 2026, so CI cannot run either.
Nothing was flashed.
