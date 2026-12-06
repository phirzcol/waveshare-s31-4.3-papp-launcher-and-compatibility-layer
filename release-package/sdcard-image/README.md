# S31 SD-card starter image

Copy the contents of this folder to the root of an empty FAT32 or exFAT microSD card and insert it into the S31.

The card contains prebuilt PAPPs and icons in `apps/`, shared controller maps in `config/`, and optional editor fonts in `fonts/`. The `roms/` and `saves/` directories are empty placeholders. No Wi-Fi credentials or personal data are included.

The image contains 14 emulator PAPPs, four game-engine PAPPs, 11 Education PAPPs, six S31 apps, four system apps, and 11 test/diagnostic PAPPs. The launcher scans app folders recursively. The P4 community catalog is available separately from the launcher's Store.

No ROMs, BIOS files, commercial game data, saves, personal media, or documents are provided. Add only files you are legally entitled to use. The SNES and Neo Geo packages and the PDF viewer are intentionally not included; see the repository's [app origins and notices](../docs/APP-ORIGINS.md).

PAPP files are native code, not sandboxed applications. Only install packages from sources you trust.
