# App origins and notices

PAPPs are native code and are not sandboxed. Each package may have a separate author, license, and dependency set. The repository-level MIT license does not replace those package terms.

## P4 category

| Package group | Count | Origin and license information |
|---|---:|---|
| Community | 27 | Original `app.json` files are preserved under [`apps/p4/metadata`](../apps/p4/metadata). They retain the author, license identifier, description, and upstream source URL when supplied. Follow each package's own license and source link. |
| Education | 11 | PAPPs are built from the Education app sources in the public [ESP32-P4 Launcher](https://github.com/giltal/ESP32_P4_Launcher/tree/main/apps/education). Check the upstream project and component notices for the exact terms. |

The P4 launcher project identifies its original launcher code as MIT, but explicitly excludes emulator and game-engine code from that blanket license. GPL/AGPL packages require their corresponding source and notices; source links are retained in the community metadata. Packages with non-commercial code terms are not redistributed in this repository.

## S31 and system categories

| Package group | Packages | Source status |
|---|---|---|
| S31 | `breakout`, `calc`, `calculator`, `photos`, `video`, `weather` | These are binaries currently used on the S31 card. Where an app derives from P4 launcher code, use the matching source and notices in the public [ESP32-P4 Launcher](https://github.com/giltal/ESP32_P4_Launcher), including its [`apps/` tree](https://github.com/giltal/ESP32_P4_Launcher/tree/main/apps). S31-specific source is not included in this binary release. |
| System | `clock`, `files`, `music`, `write` | Clock, Files, and Write have P4 launcher source counterparts. Music and other S31-specific changes are part of the upcoming source release. |
| Scraps | 11 diagnostics and experiments | Test binaries from the active S31 card; their source is not included in this release. |

Some S31 work also started in [phirzcol/working_stack](https://github.com/phirzcol/working_stack). The remaining S31 source is planned for publication after Monday, following a separate review. No source tree has been copied into this repository.

The Music and Video PAPPs include [`dr_libs` decoder headers](https://github.com/mackron/dr_libs/tree/35b5c392cc15456736c440a68dbe073178bbffe0); the headers offer public-domain or MIT-0 terms. Their license statements are in the upstream headers.

## Deliberately withheld

- `pdf.papp` is not included: its viewer depends on AGPL-covered MuPDF, and the S31-specific corresponding source and complete notices are not yet being released.
- The SNES and Neo Geo PAPPs are not included because the P4 source project identifies non-commercial terms in their included code.
- ROMs, BIOS files, saves, commercial game assets, and personal media are not included in either the app catalog or the SD-card image.

The editor font files in [`sdcard-image/fonts`](../sdcard-image/fonts) are accompanied by the Adafruit BSD license text supplied with those files. Controller icons and maps are sourced from the P4 SD-card template.
