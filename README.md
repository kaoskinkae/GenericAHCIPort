# GenericAHCIPort for the Gigabyte GA-Z77X-D3H

> **Original work and credits**
>
> **theracermaster** created GenericAHCIPort. The archived `Info.plist` identifies the bundle as `xyz.racermaster.GenericAHCIPort` and credits theracermaster for version 1.0.0. This guide documents the Gigabyte board configuration.

[![version · 1.0.0](https://img.shields.io/badge/version-1.0.0-166b72?style=flat)](https://github.com/kaoskinkae/GenericAHCIPort/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/GenericAHCIPort/total?label=downloads&color=385878)](https://github.com/kaoskinkae/GenericAHCIPort/releases)

This configuration targets drives attached to the gray **GSATA3 6 and 7** ports. On the example system, macOS either missed these drives or displayed them as external disks.

| Component | Reference hardware |
| --- | --- |
| Motherboard | Gigabyte GA-Z77X-D3H, revisions 1.0 and 1.1 |
| SATA controller | Marvell 88SE9172, 6 Gb/s |
| Bootloader | OpenCore (instructions below) or Clover |

## Kext history

**[Download GenericAHCIPort-1.0.0-RELEASE.zip](https://github.com/kaoskinkae/GenericAHCIPort/releases/download/1.0.0/GenericAHCIPort-1.0.0-RELEASE.zip)** · Latest in this archive · [SHA-256](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#genericahciport)

| Release | Kext version | File date | Uploaded (UTC) | Download |
| --- | --- | --- | --- | --- |
| [1.0.0](https://github.com/kaoskinkae/GenericAHCIPort/releases/tag/1.0.0) | 1.0.0 | 2017-07-30 | 2025-04-19 | [ZIP ↓](https://github.com/kaoskinkae/GenericAHCIPort/releases/download/1.0.0/GenericAHCIPort-1.0.0-RELEASE.zip) |

<sub>File dates come from the main kext’s `Info.plist` modification time. The ZIP name follows the release tag. The version inside the kext may differ.</sub>

## Test with OpenCore

1. Keep a bootable copy of your working EFI on a separate USB drive. Confirm the affected drive is on the Marvell controller.
2. Locate `GenericAHCIPort.kext` in [GenericAHCIPort-1.0.0-RELEASE.zip](https://github.com/kaoskinkae/GenericAHCIPort/releases/tag/1.0.0). Copy it to `EFI/OC/Kexts/` on the test EFI.
3. Open `config.plist` in ProperTree and run **OC Snapshot** on the OC directory. Review the changes, including any unrelated entries.
4. Confirm the new entry under **Kernel → Add** is enabled. Save and boot the test EFI.
5. Check the drive in System Information and Disk Utility. Verify detection and internal status separately. If a previously visible disk disappears, return to the original EFI.

![Screenshot](https://github.com/user-attachments/assets/8e01b08f-21b4-4f70-bf27-e94988714255)

Based on the Hackintosh community's work on generic AHCI controllers.

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#genericahciport) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
