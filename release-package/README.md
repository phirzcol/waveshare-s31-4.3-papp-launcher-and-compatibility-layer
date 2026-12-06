# Waveshare S31 PAPP Launcher

This repository packages the ESP32-S31 launcher firmware, PAPP downloads, and a clean SD-card starter image. The S31 launcher can run some ESP32-P4 PAPPs through its P4 compatibility profile; this is a compatibility layer, not a guarantee that every P4 app works.

## PAPP downloads

The launcher Store reads `.papp` files directly from these folders:

| Folder | Contents |
|---|---|
| [`apps/p4`](apps/p4) | 38 P4 packages: 27 community apps and 11 Education apps |
| [`apps/s31`](apps/s31) | Six S31-targeted apps |
| [`apps/system`](apps/system) | Clock, Files, Music, and Write |
| [`apps/scraps`](apps/scraps) | Eleven test and diagnostic packages |

P4 community attribution, license identifiers, and upstream source fields are retained under [`apps/p4/metadata`](apps/p4/metadata). The Store downloads only the flat `.papp` files in each category folder.

## Clean SD-card starter image

Copy the contents of [`sdcard-image`](sdcard-image) to the root of a FAT32 or exFAT card. It includes PAPPs and icons, shared controller maps, the optional editor fonts and their license, and empty ROM/save directories. The P4 community Store packages can be downloaded separately from the launcher.

The image intentionally contains no ROMs, BIOS files, game data, saves, Wi-Fi credentials, personal media, or documents. Add only data you are legally entitled to use. The starter image also omits the SNES and Neo Geo PAPPs because their included code has non-commercial terms.

## Firmware

[`firmware/s31_launcher.bin`](firmware/s31_launcher.bin) is the app image for OTA/app updates. The same folder contains the bootloader, partition table, flash offsets, and generated flasher arguments for a first-time serial flash.

- Target: `esp32s31`
- Build environment: ESP-IDF 6.1.1
- Flash layout: bootloader `0x2000`, partition table `0x8000`, app `0x10000`
- App image SHA-256: `C343A0533A401F648A61A715D50D9FC70EC119AA1233AC09590512B77BD7671A`

Confirm the board and flash layout before writing firmware. Do not use this image on an ESP32-P4.

## Compatibility and controls

See [PAPP compatibility](docs/PAPP-COMPATIBILITY.md) for supported legacy services and limitations in both directions. P4 apps should use the P4 compatibility launch profile; S31-native apps should use the S31 profile. Per-app launch preferences are retained by the launcher. Keyboard/mouse input and the P4 FPS-key profile are described there as well.

## Source status and licenses

P4-derived apps point to the public [ESP32-P4 Launcher source](https://github.com/giltal/ESP32_P4_Launcher); community package metadata retains each app's own source and license information. Some S31 app work also started in [phirzcol/working_stack](https://github.com/phirzcol/working_stack).

The S31-specific source is not included in this binary release. Its publication is planned for after Monday, following a separate source review. The [root MIT license](LICENSE) does not replace the individual licenses of bundled PAPPs or third-party components; see [app origins and notices](docs/APP-ORIGINS.md).

The PDF PAPP is intentionally held back until its S31-specific corresponding source and AGPL notices can be released. The SNES and Neo Geo PAPPs are not redistributed here because of non-commercial code terms.
