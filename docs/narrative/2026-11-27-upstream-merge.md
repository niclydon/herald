# Upstream merge, 2026-11-27: muse-gadget-sdk at a5f809f

The fork's herald branch took its next upstream merge, taking
the seventy commits between 08e5980 and a5f809f: the
ble-preview release ("Muse Gadgets on Bluetooth Devices",
tag ble-preview at a5f809f, published 2026-11-27) — the
musegadgets BLE protocol with test vectors (#523), portable
Link setup / device session / RNG libraries (#524), LC3 and
SBC codecs (#522), ESP32 gadgets over BLE with Live call
(#525, #526), the Seeed XIAO nRF54L15 as the first Zephyr
gadget (#527), BLE in the Muse Gadgets Test apps and bench
tools (#528), and BLE follow-ups (#535, #537). Also in the
batch: M5Stack CoreS3 Lite (#455) and CoreMatrix (#446)
boards, reTerminal E1003 (#456), Hey Muse wake-word help
(#458), HACL* Curve25519 (#463), TLS session resumption
(#468, #475), pairing and log hygiene (#471), Home Link
net.forward and UDP relay (#486, #487), known server hosts
hardening on ESP32 and Linux (#505, #507), the Linux control
stream moved to the Gadget API (#515), and an installer
trust-store check (#516). The merge commit is 728adb2, on
top of 33bab55. The Furnace mirror clone fast-forwarded the
same range to a5f809f. This was also the tenth intake under
the estate pattern: niclydon/muse-gadget-sdk-estate advanced
the same range in the same run (merge 0311ee0, sync log at
a367393; both documented patches re-verified, Patch 1 grep 2
and Patch 2 grep 3).

Live upstream HEAD at intake time was a5f809f itself (the
ble-preview tag and main coincide), so this merge leaves no
gap to live upstream HEAD.

## The merge

Eight conflicts, all resolved as unions keeping both sides
unless noted:

- esp32/README.md: Herald's Build Herald line kept, with
  upstream's My Muse avatar paragraph added after it.
- esp32/devices/README.md: Herald's two-line board
  description kept ahead of upstream's updated features
  table (which adds the CoreMatrix, CoreS3 Lite and
  reTerminal E1003 columns).
- esp32/main/CMakeLists.txt (three hunks, one shape):
  Herald's conditional source blocks (external RGB test,
  LED reactive, remote LEDs/management, mic, show, BLE
  central, LAN) and upstream's new blocks (SDK token
  console, avatar sync, the product-control validation,
  the LAN cert/key block ahead of the product-control
  compile definitions) each kept, with the shared trailing
  endif() closing the upstream block in each hunk.
- esp32/main/app.c (six hunks): Herald's herald_lan include
  kept beside upstream's muse_restart/muse_bootguard
  includes; the BLE-stack guard in both places is the union
  form (CONFIG_MUSE_ENABLED || CONFIG_HOMEHUB_BLE_PERSISTENT
  || CONFIG_MUSE_GADGET_BLE_AUDIO || CONFIG_HOMEHUB_BLE_CENTRAL);
  upstream's SAFE-mode command gate (safe_mode_refuses) sits
  ahead of Herald's dispatch blocks in on_ws_command, and
  Herald's ble_central_init() call is kept ahead of
  upstream's bootguard SAFE block before ble_server_start.
  The sixth hunk was a false pairing by the merge: Herald's
  app_run init chunk against upstream's new
  run_ble_standalone tail. It was resolved for upstream's
  side there, and Herald's remote_preferences_init() was
  restored in app_run itself, after config_store_init(),
  where it belongs; it appears exactly once, in app_run.
- esp32/main/identity.c: Herald's friendly-name BLE
  override kept as the first branch; upstream's new default
  name (PRODUCT_CODE plus the Bluetooth-address tail) is the
  else branch.
- esp32/main/led_status.c: Herald's no-ring voice_render
  stub kept, with upstream's bench_cue_yields added.
- esp32/main/ota.c: upstream's new OTA owner claim
  (Wi-Fi vs Bluetooth arbitration) kept, with Herald's
  ota_start heap log and 8192-byte task stack kept in place
  of upstream's 16384.
- esp32/main/wifi_mgr.c: Herald's successful-joins counter
  and wifi_mgr_reconnect_count kept, with upstream's
  unpin_bssid added.

Everything else auto-merged.

## Standing decisions verified after the merge

Verified line by line, not assumed:

- ble_central kept and registered exactly once:
  esp32/main/ble_central.c/.h and herald_lan.c/.h are
  byte-identical to the pre-merge branch (empty diff vs
  33bab55); ble_central.c appears exactly once in
  esp32/main/CMakeLists.txt, line 82, under the
  CONFIG_HOMEHUB_BLE_CENTRAL conditional at line 81.
- Dispatch union intact: upstream's SAFE-mode gate first
  (app.c line 2912), then Herald's show.* (2918), its six
  ble.* names via ble_central_command (2924), and
  remote_device_command (2937), all ahead of upstream
  ble_commands_handles (2957). The BLE-stack guard union
  form appears in both shutdown_ble_task and the
  setup-complete path.
- OTA files: the merged ota.c diff against upstream
  a5f809f is exactly Herald's pre-existing customizations
  (the esp_heap_caps include, the ota_start heap log, and
  the 8192-byte OTA task stack, now also carrying its
  8 KB comment against upstream's new 16 KB comment line);
  the sorted +/- diff against upstream differs from the
  pre-merge diff only by that comment pair. ota.h has no
  diff against upstream.
- CMake arrangements intact (esp32/main/CMakeLists.txt):
  Herald LAN source block at line 85 and the cert/key block
  at line 250 stand ahead of upstream's device_guide
  assembly (line 265 onward), fast_gcm section (line 343)
  and ble_coex section (line 364). esp32/tools/board.sh
  carries only upstream's board additions (CoreMatrix,
  reTerminal E1003) over the pre-merge file, and keeps
  Herald's entries (hw678-n16r8-herald at lines 52/142-145,
  BOARD_PRIVATE_CONFIG at lines 184-186).
- identity.c: the friendly-name override is at lines
  123-124, ahead of upstream's new default-name block.
- No conflict markers anywhere: git grep over the tracked
  tree at final HEAD returns none.

## Gates

Linux pytest: 1468 passed, 1 failed, 5 skipped, 1
deselected in 115.73 s. The deselected test is
tests/test_send_and_wait.py::test_a_stalled_transport_cannot_hold_the_caller_past_its_deadline,
which hangs indefinitely in this environment, on pristine
upstream too; it was deselected from the start. The one
failure is test_call_keeps_five_seconds_of_held_pcm_with_transcripts[transcript-audio_only]
in test_voice_events.py, the timing-sensitive held-PCM
family whose counts vary run to run under full-suite load
(recorded Nov 13, 2026); run in isolation it passes on both
the merged Herald tree (4 passed in 21.06 s) and the
pristine mirror at a5f809f (4 passed in 21.42 s), so it is
not a merge defect. ShellCheck on linux/install.sh: clean,
exit 0. The esp32/tests host harness was not re-attempted:
it does not complete on Furnace within 1200 s and is not a
gate.

ESP32 compile is not verified. No ESP-IDF toolchain exists
on Furnace, and GitHub Actions on the niclydon account is
billing-blocked until Dec 1, 2026, so CI cannot run either.
Nothing was flashed.
