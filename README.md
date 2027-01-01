# FT105 Fingerprint Driver Manager for Windows

> [!WARNING]
> **Security Notice and Disclaimer**
>
> This unofficial, community-developed driver management utility has not undergone an independent security audit, formal certification, or comprehensive third-party validation. The proprietary Microarray driver is obtained separately; its internal implementation has not been independently verified by this project.
>
> Use of this software is at your own risk. No guarantees are provided regarding security, reliability, biometric accuracy, or suitability for security-critical environments. Retain an alternative authentication method, such as a password.
>
> This software is provided without warranty, subject to the terms of its applicable license.

![Release](https://img.shields.io/badge/release-3.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue)
![Architecture](https://img.shields.io/badge/architecture-x64-lightgrey)
![License](https://img.shields.io/badge/license-LGPL--2.1--or--later-green)

Portable driver management for the Microarray FT105 fingerprint reader.

<p align="center">
  <img src="docs/sensor.jpg" width="46%" alt="FT105 angled view">
  <img src="docs/sensor-front.jpg" width="46%" alt="FT105 front view">
</p>

<p align="center">
  <em>Product illustrations based on the actual FT105 reader.</em>
</p>

## Application preview

<p align="center">
  <img src="docs/ft105-manager-screenshot.png" width="420" alt="FT105 Fingerprint Driver Manager 3.0 main menu">
</p>

## About

FT105 Fingerprint Driver Manager is a standalone Windows
utility for managing the Microarray FT105 fingerprint
reader driver.

The Linux implementation is maintained separately.

## Supported hardware

| Property | Specification |
|---|---|
| Manufacturer | Microarray |
| Device | FT105 |
| USB ID | `3274:8002` |
| Operating system | Windows 10 and 11 |
| Architecture | x64 |
| Manager version | 3.0 |

## Download

| Package | Download |
|---|---|
| Portable ZIP | [FT105-3.0-x64.zip](downloads/FT105-3.0-x64.zip) |
| Standalone executable | [FT105.exe](downloads/FT105.exe) |
| Integrity verification | [SHA256SUMS](downloads/SHA256SUMS) |

See also [GitHub Releases](https://github.com/serafin88/ft105-windows-driver-manager/releases).

## Getting started

1. Download the portable ZIP.
2. Extract it to a writable directory.
3. Run `FT105.exe` from a non-elevated session.
4. Select Diagnostics (8) to inspect the installed driver.
5. Follow the appropriate user guide.

Driver changes require explicit confirmation and Windows UAC.

The proprietary Microarray driver package is obtained
separately using the Download option.

## Documentation

| Document | Description |
|---|---|
| [English user guide](source/README-EN.txt) | Usage and driver management |
| [Český návod](source/README-CZ.txt) | Česká uživatelská dokumentace |
| [Development guide](DEVELOPMENT.md) | Build and maintenance |
| [Source code](source/) | Manager implementation |
| [Third-party components](THIRD_PARTY.md) | Provenance and licensing |

## Related projects

| Project | Platform |
|---|---|
| [FT105 libfprint driver](https://github.com/serafin88/ft105-libfprint) | Linux |
| [FT9201 libfprint driver](https://github.com/serafin88/ft9201-libfprint) | Linux |

## License and credits

Copyright (C) 2026 Tomas Vafek.

The original FT105 manager code, tools, documentation
and icon are licensed under LGPL-2.1-or-later.

- [Complete license text](source/LICENSE)
- [Copyright and licensing notice](source/NOTICE.txt)
- [Third-party components and provenance](THIRD_PARTY.md)
- [Original validated release source](https://github.com/serafin88/ft105-libfprint/tree/d89ed836ede0f65da5a0e4311c3dca409b2b12ef/windows/3.0/source)

The proprietary Microarray driver is excluded from
the project license and must be obtained separately.
