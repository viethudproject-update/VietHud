# VietHud Project

**Affordable, customizable automotive HUD firmware for ESP32.**

VietHud Project is an independently developed embedded automotive display project focused on making smart driving information more accessible to electronics enthusiasts and the DIY community, particularly in Vietnam.

## Features

- Real-time speed and speed-limit visualization
- Navigation guidance, lane information and traffic alerts, where supported by the connected application
- Customizable dashboard layouts and boot logos
- Configurable speed offsets and audible alerts
- Bluetooth connectivity
- Wi-Fi configuration portal and OTA firmware updates
- Touch controls on supported hardware

## Hardware support

| Platform | Connectivity | Display |
| --- | --- | --- |
| ESP32-WROOM-32D | Bluetooth Classic (SPP) and BLE | GC9A01, 240 × 240 |
| ESP32-S3 | BLE | GC9A01, 240 × 240 |
| ESP32-S3 Touch | BLE | GC9A01 with CST816S touch controller |

Features and compatibility may vary by firmware version and hardware configuration.

## Technology stack

- ESP-IDF and FreeRTOS
- Embedded C/C++
- LVGL graphics library
- Bluetooth Classic and Bluetooth Low Energy
- Wi-Fi and over-the-air firmware updates

## Firmware downloads

Visit the [GitHub Releases page](https://github.com/viethudproject-update/viethudproject/releases) for available firmware packages and release notes.

Before installing firmware, verify your board, display controller and hardware revision. Follow the instructions accompanying the selected release. Do not flash firmware intended for a different hardware configuration.

## Project goals

- Reduce the cost and complexity of building a customizable automotive HUD.
- Improve firmware stability, responsiveness and resource efficiency.
- Expand compatibility with additional ESP32 boards and display configurations.
- Provide practical documentation and accessible firmware updates for DIY users.
- Encourage community feedback and knowledge sharing.

## Roadmap

- [ ] Expand support for higher-resolution circular displays.
- [ ] Improve Bluetooth compatibility and connection reliability.
- [ ] Refine dashboard layouts and navigation visualization.
- [ ] Improve OTA update reliability and recovery workflows.
- [ ] Expand hardware documentation and installation guides.
- [ ] Strengthen regression testing across supported hardware.

## Feedback and community

Bug reports, hardware compatibility feedback and feature suggestions are welcome through [GitHub Issues](https://github.com/viethudproject-update/viethudproject/issues), where available.

When reporting an issue, please include your hardware model, firmware version, steps to reproduce the problem and relevant logs or screenshots. Remove any personal information before sharing logs.

## Source code and licensing

This repository is intended for project documentation, firmware distribution and release tracking. The complete firmware source code is not publicly distributed through this repository. Public availability of firmware binaries does not imply an open-source license. Any applicable distribution or usage terms are provided with the relevant release.

Third-party libraries and components remain subject to their respective licenses.

## Disclaimer

VietHud Project is an independent DIY engineering initiative and is not affiliated with or endorsed by third-party navigation application providers or automotive manufacturers.

The firmware is intended for informational and experimental use. It is not a substitute for vehicle instruments, official road signs or safe driving practices. Never configure or interact with the device while driving.

---

**VietHud Project** — Independent embedded automotive technology development in Vietnam.
