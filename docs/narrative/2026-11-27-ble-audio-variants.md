# BLE audio variants — November 27, 2026

Nic's direction, same day as the ble-preview intake: BLE audio on all
gadget boards, with the AIPI fleet piloting on yellow first and the
fleet reflash happening when he is home.

Following upstream's own pattern (a per-profile `-gadget` overlay with
CONFIG_MUSE_GADGET_BLE_AUDIO=y, loaded when a board sets gadget=1 in
tools/muse/board.sh, as watcher-gadget and s3-gadget already do):

- esp32/devices/sdkconfig.muse-aipi-gadget (new) and board
  `aipi-gadget`: the AIPI Lite fleet (blue/yellow/red) gains
  hold-to-talk and Live call over BLE via the Muse app, beside the
  existing Wi-Fi Link path. Identity stays in sdkconfig.muse-aipi.
- esp32/devices/sdkconfig.muse-waveshare-s3-18-gadget (new) and
  board `s3-18-gadget`: the same for Glance (Waveshare S3 Touch
  AMOLED 1.8), plus avatar face.
- esp32/devices/sdkconfig.hw678-n16r8-herald-ble (new) and board
  `hw678-n16r8-herald-ble` in tools/board.sh: Herald plus the
  musegadgets BLE service, loaded after the stock Herald overlay so
  the default Herald build is unchanged. Herald has speaker output
  but no microphone, so this variant is for BLE setup, status and
  playback-side use.

The estate repo (niclydon/muse-gadget-sdk-estate) carries the two
-gadget overlays and board entries as its Patch 3, recorded in
ESTATE-PATCHES.md.

Verification: bash -n and shellcheck clean on both board.sh files.
Not verified: ESP32 compilation (no ESP-IDF toolchain on Furnace;
GitHub Actions billing-blocked until Dec 1, 2026), and Herald's
BLE-central coexistence with the new service at runtime. Both are
gates for the at-home reflash session, yellow first, MAC gate and
factory backup before any flash.
