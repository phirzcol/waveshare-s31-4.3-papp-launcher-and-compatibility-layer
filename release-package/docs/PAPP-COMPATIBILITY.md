# PAPP compatibility

The S31 launcher provides a P4 compatibility profile that translates a limited set of legacy PAPP service interfaces. It does not emulate ESP32-P4 hardware or make every P4 package portable.

## P4 PAPPs on the S31

Launch a P4-built PAPP with the **P4 compatibility** profile. The adapter exposes these service prefixes:

| Service | S31 compatibility surface | Important limits |
|---|---|---|
| SYS | P4-compatible SYS v3 surface | Includes the P4 base and UTC-time entry |
| MEM | v1 | Supports the P4 FAST, DMA, and LARGE capability flags |
| FS | v1/v2, depending on the native filesystem | Filesystem access is through the launcher; it is not raw SD access |
| THRD | v1 | Higher thread-interface versions are not adapted |
| DISP | v3 | No v4 exclusive direct full-screen surface |
| INPT | v2 base; v3 with keyboard; v6 when the mouse path is available | Version and available controls depend on connected input devices |
| AUDI | v1 | The v2 checked-close extension is not exposed |
| UI | v2, when available | Newer UI extensions are not adapted |

Keyboard and mouse events can be translated through the S31 input manager. Select the app's P4 compatibility/input profile in the per-app launcher settings; the choice is retained. The P4 FPS-key option is available for apps that expect keyboard movement and aiming controls.

P4 PAPPs that use only supported interfaces may run. Apps requiring a newer interface version, direct P4 hardware, or an unlisted service may fail to load or may lack that feature. In particular, the P4 compatibility lookup does not expose NET, BLE, JPEG, AVI, or HTTP services. Display, audio, input, and UI compatibility is limited to the versions in the table.

## S31 PAPPs on the P4

Reverse compatibility is not guaranteed. A P4 launcher can run an S31 PAPP only if it provides every imported interface at a compatible version. S31-only services and S31-specific hardware behavior are not supplied by the P4 compatibility adapter, so an S31 app that imports them will not run unchanged on the P4.

## Input and per-app setup

The launcher can select an input profile per app and map keyboard/mouse input to the controls the app requests. A profile changes input behavior; it does not convert an S31-only ABI or implement missing hardware services. Keep the S31 profile for native S31 apps and choose P4 compatibility for P4-built packages.

## Package sources and status

The P4 category contains 27 community packages with their upstream `app.json` metadata and 11 Education packages sourced from the P4 launcher project. Packages have different licenses and dependencies; see [`APP-ORIGINS.md`](APP-ORIGINS.md).

The currently published S31 category has six packages. The PDF PAPP is withheld until its S31-specific corresponding source and AGPL notices can be released. The SNES and Neo Geo PAPPs are omitted because their included code has non-commercial terms. No ROMs, BIOS files, or commercial game data are included.
