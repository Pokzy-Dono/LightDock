# LightDock – firmware

LightDock is a 3D printed MIDI controller for Lightroom Classic: 25 keys, 5 knobs and RGB lights that show the active layer, on a custom PCB with an RP2040 Pro Micro.

This repository only holds the firmware, because MakerWorld can't host firmware files.
Everything else is on the MakerWorld page: the 3MF print files, the PDF assembly guide, the PCB Gerbers, the Vial layout and the MIDI2LR profile.

- MakerWorld: https://makerworld.com/en/@Pokzy (search "LightDock")
- Full build video: https://youtu.be/i-Yo3bDl9ZE

## Flash the firmware

File: `LightDock_V1_firmware_Vial.uf2` (QMK with Vial, for the RP2040 Pro Micro).

1. Hold the **BOOT** button on the Pro Micro while you plug in the USB-C cable. It shows up as a USB drive.
2. Drag `LightDock_V1_firmware_Vial.uf2` onto that drive.
3. The board restarts by itself and the LEDs light up.

Then load the layouts from the MakerWorld zip: `LightDock_Layout.vil` in Vial (File > Load saved layout) and `LightDock_Midi2Lr_Layout.xml` in MIDI2LR (Load).

## Software

- Vial: https://get.vial.today/
- MIDI2LR: https://rsjaffe.github.io/MIDI2LR/
