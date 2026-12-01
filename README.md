# Lenovo Yangtian AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Yangtian AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Yangtian S550 14ARE Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-S550-14ARE-Ryzen-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-s550-14are-efi/) |
| **Lenovo Yangtian V14 V15 S550 14ARE 15ARE** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-V14-V15-S550-14ARE-15ARE-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-wei6-v14-v15-s550-are-efi/) |

## Model Notes & BIOS Settings

### Lenovo Yangtian S550 14ARE Ryzen

This laptop has no dGPU.

The trackpad does not work.

### Lenovo Yangtian V14 V15 S550 14ARE 15ARE

With a 6-core CPU, macOS Ventura is still recommended; upgrading to Sonoma or Sequoia is not advised as it causes noticeable lag.

Known Issue: The trackpad does not work well—basic input works, but the Trackpad preference pane is missing.

macOS Ventura is recommended.

This laptop has no dGPU.

The trackpad does not work.

V14 ARE and Yangtian V14 14ARE are essentially the same model.

Compatible models:

Lenovo V15-ARE

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Yangtian-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
