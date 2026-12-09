# LightDock

LightDock is a 3D printed MIDI controller for Lightroom Classic: 25 keys, 5 knobs and RGB lights that show the active layer, on a custom PCB with an RP2040 Pro Micro.

This repository holds the electronics files: PCB, firmware and layouts.
The 3D print files (Bambu Studio 3MF) and the PDF assembly guide are on MakerWorld.

- MakerWorld (3D files + PDF guide): https://makerworld.com/en/models/3779894-lightdock-3d-printed-lightroom-midi-controller
- Full build video: https://youtu.be/QN7RgDThLDw

## Files

| File | What it is |
|---|---|
| `PCB/LightDock_V1_PCB_Gerbers.zip` | Gerber files for the board. Upload the zip as it is, without unzipping it, to JLCPCB or any PCB service: 2 layers, 1.6 mm, 151.5 × 118.3 mm. Settings are on the "Order the custom PCB" page of the guide. |
| `PCB/LightDock_V1_schematic.pdf` | The circuit. Every reference is printed on the board: S-G1 = switch socket, D-G1 = its diode, D1 to D16 = RGB LEDs, SW1 to SW5 = encoders. |
| `LightDock_V1_firmware_Vial.uf2` | Firmware for the RP2040 Pro Micro (QMK with Vial). |
| `Layouts/LightDock_Layout.vil` | Key and knob layout for Vial. |
| `Layouts/LightDock_Midi2Lr_Layout.xml` | MIDI2LR profile that maps every key and knob to Lightroom Classic. |

To download one file, open it and click the download button. To get everything at once: **Code → Download ZIP**.

## Flash the firmware

1. Hold the **BOOT** button on the Pro Micro while you plug in the USB-C cable. It shows up as a USB drive.
2. Drag `LightDock_V1_firmware_Vial.uf2` onto that drive.
3. The board restarts by itself and the LEDs light up.

## Load the layouts

- **Vial**: with the LightDock plugged in, File > Load saved layout, then pick `LightDock_Layout.vil`.
- **MIDI2LR**: in the MIDI2LR window, click Rescan MIDI devices, then Load, and pick `LightDock_Midi2Lr_Layout.xml`.

## MIDI2LR settings that are not in the profile

The .xml profile only says which key or knob does what. Three settings live elsewhere and must be set once by hand:

1. **Knob mode**: in the MIDI2LR window, set the knobs (CC messages) to "Binary Offset" instead of the default "Absolute" (right-click a knob's line). Without it, the knobs don't turn values smoothly.
2. **Keyboard shortcuts**: in Lightroom Classic, open the MIDI2LR options (File > Plug-in Extras), tab "Others":

   | Shortcut | Keys | Shortcut | Keys |
   |---|---|---|---|
   | 1 | Cmd + Backspace | 7 | Return |
   | 3 | Option + X | 8 | Cmd + Z |
   | 4 | Space | 9 | Cmd + Y |

   On Windows, Cmd = Ctrl and Option = Alt.
3. **Library filters**, same window, tab "Library filters": Filter 1 = Flagged, Filter 2 = Filters Off.

## Software

- Vial: https://get.vial.today/
- MIDI2LR: https://rsjaffe.github.io/MIDI2LR/

## License

The PCB files and layouts are shared for personal, non-commercial use. Please don't re-upload them elsewhere: link to this repository or to the MakerWorld page instead. If you share your build online, a credit and a link back are always appreciated.

The firmware is built with QMK and Vial (GPL-2.0).
