# Beelink Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Beelink Desktop** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Beelink SER5 MAX** | - | - | macOS | [Download 7z](https://github.com/ocboot/Beelink-Desktop-Hackintosh-EFI/releases/download/latest/Beelink-SER5-MAX-EFI.7z) · [Details](https://ocboot.com/beelink-ser5-max-efi/) |

## Model Notes & BIOS Settings

### Beelink SER5 MAX

Mini-PC build.

Note: AMD iGPU-only builds are not recommended for production use.

The default config.plist is configured for the Intel AX200 Wi-Fi card. If you have installed a supported Broadcom wireless card, use config-Broadcom.plist instead. Note that on macOS Sonoma 14, Broadcom Wi-Fi cards require OpenCore Legacy Patcher (OCLP).

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Beelink-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
