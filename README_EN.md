# MobileRF

[简体中文](README.md) · [Hardware](https://github.com/MobileRF/MobileRF-Hardware) · [Firmware](https://github.com/MobileRF/MobileRF-Firmware) · [Android](https://github.com/MobileRF/MobileRF-Android) · [iOS](https://github.com/MobileRF/MobileRF-iOS)

MobileRF connects a phone or tablet to an ESP32-C3 and a CC1101 over Bluetooth LE. The board captures demodulated pulses and generates waveforms. The app displays the signal, stores JSONL recordings, decodes frames and previews multi-zone lighting sequences. The CC1101 does not capture wideband IQ.

![Rev D assembly render](https://raw.githubusercontent.com/MobileRF/MobileRF-Hardware/hardware-1/DIY/RevD/enclosure/Assembled.png)

## Start here

1. Build the Android 10+ or iOS 17+ client using the links above. Try the red-to-green sample in the archive tab without hardware.
2. Choose [Rev D](https://github.com/MobileRF/MobileRF-Hardware/tree/main/DIY/RevD) for a hand-soldered carrier with plug-in modules, or [Rev C](https://github.com/MobileRF/MobileRF-Hardware/tree/main/Pro/RevC) for an integrated PCB. Both are engineering previews. Check the assembly notes before ordering.
3. Follow the firmware README to build and initialize a blank ESP32-C3 with your own signing key. Official [OTA images](https://github.com/MobileRF/MobileRF-Firmware/releases) require a compatible signing key and are not full flash images.
4. Select the board in the app, compare the pairing code with the USB console and press BOOT to confirm. Firmware 0.4.3 remembers five phones and accepts one connection at a time.

Only test transmission on your own equipment in an authorized, shielded environment. Do not interfere with live events or third-party equipment.

Hardware designs use CERN-OHL-S-2.0. Client and firmware code use GPL-2.0-or-later. Original documentation in this repository uses [CC BY-SA 4.0](LICENSE), excluding the project logo and third-party marks.
