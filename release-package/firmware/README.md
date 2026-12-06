# S31 firmware bundle

`s31_launcher.bin` is the app-partition image for an OTA/app update. For an initial serial flash, use the bundled bootloader and partition table as well:

| Image | Offset |
|---|---:|
| `bootloader/bootloader.bin` | `0x2000` |
| `partition_table/partition-table.bin` | `0x8000` |
| `s31_launcher.bin` | `0x10000` |

The image was built for the Waveshare ESP32-S31 4.3-inch target with ESP-IDF 6.1.1 and a 16 MB flash layout. Verify the board and partition layout before flashing. This is not an ESP32-P4 firmware image.

For ESP-IDF installations that provide `esptool.py`, the generated settings correspond to:

```powershell
esptool.py --chip esp32s31 write_flash --flash_mode dio --flash_freq 80m --flash_size 16MB `
  0x2000 bootloader/bootloader.bin `
  0x8000 partition_table/partition-table.bin `
  0x10000 s31_launcher.bin
```

`flasher_args.json` and `flash_args.txt` are the generated build outputs. App image SHA-256:

```text
C343A0533A401F648A61A715D50D9FC70EC119AA1233AC09590512B77BD7671A
```
