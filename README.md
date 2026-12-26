# Rapid Fire T43 Diagnostic Simulator
### Raspberry Pi Edition · Version 1.0.0

[**Download the Raspberry Pi installer ZIP**](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator-raspberry-pi/releases/download/v1.0.0/Rapid-Fire-T43-Diagnostic-Simulator-1.0.0-Raspberry-Pi-arm64.zip) · [Owner guide (PDF)](Owner-Guide.pdf) · [SHA-256 checksums](SHA256SUMS.txt) · [Release notes](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator-raspberry-pi/releases/tag/v1.0.0)

[Application licence](LICENSE.txt) · Free for **personal, private, non-commercial use only**. Business use requires separate written permission from Rapid Fire. Third-party licences and your rights in your own files remain unchanged.

The installer ZIP includes LICENSE.txt. After installation, the same file is in `/usr/share/doc/rapid-fire-t43/`. Use the [current release checksums](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator-raspberry-pi/releases/download/v1.0.0/SHA256SUMS.txt) for the refreshed installer ZIP.

Monitor a T43 transmission, mark a shift and replay a drive on a Raspberry Pi touchscreen. Rapid Fire confirms USB diagnostics work with the OBDX Pro GT on its Raspberry Pi setup.

![Rapid Fire T43 dashboard showing a simulated drive with six channels and a replay marker](dashboard.png)

## Install on a Raspberry Pi

Use **64-bit Raspberry Pi OS with Desktop**, Bookworm or Trixie. Check the [Raspberry Pi OS compatibility list](https://www.raspberrypi.com/software/operating-systems/) for your model. Performance varies with the board and display. The touch layout is designed for 1540 × 720.

1. Download the **Raspberry Pi ARM64 ZIP** above. The automatic GitHub source archives contain documentation only.
2. Compare your download with the [published checksums](SHA256SUMS.txt). The package is unsigned. If a checksum differs or a security tool detects a threat, stop and report the issue.
3. Extract the whole ZIP on the Pi. Stay online for installation. Right-click a blank area in the folder containing `install.sh` and choose **Open in Terminal**.
4. Run `sh install.sh` as your normal desktop user. Review the packages and confirm. If you grant access to serial ports, sign out and back in.
5. Open **Accessories → Rapid Fire T43** and tap **Example**. This simulated drive works offline without hardware or firmware.

For updates, close the app and run the installer from a newly extracted folder. Drive files are stored separately.

## Connect the OBDX Pro GT

While parked, close other scan tools and power the adapter from the vehicle. Connect a USB data cable to the Pi. Choose **USB**, keep **Auto** selected and tap **Check GT**. After the app confirms the adapter, tap **Connect** to start read-only logging. Tap **End live session** before unplugging it or switching tools. Have a passenger operate the touchscreen while moving.

[View the connection screen](connection.png) · [View the profile picker](profiles.png)

- **Profiles.** Auto uses the controller’s software ID. Hybrid / Cross-OS offers 25 reference profiles for known compatible setups. The log preserves the reported ID and the chosen reference separately.
- **Selector and gear.** Park can coincide with TCM gear code 1. Confirm range on the vehicle. Older recordings may show **Not recorded**.
- **Pressure.** The dashboard shows commands and targets. Actual hydraulic pressure requires a separate measurement. A missing value does not mean zero.
- **Wireless.** For Wi-Fi, join the GT network after installation. Bluetooth Classic requires pairing and a Linux RFCOMM port. Wireless operation depends on your setup.

## Record and review

Live drives save automatically. Tap **Mark** to flag an event. Use **Drives folder** to find CSVs and **Open drive** to review recordings from the Pi or Windows app. Drag the timeline or change replay speed from 0.25× to 10×. Keep personal logs private.

**Simulated car** uses your own compatible 2 MiB T43 image. No firmware is distributed. See the [illustrated owner guide](Owner-Guide.pdf) for requirements and troubleshooting.

## Copyright and support

Contact [Rapid Fire Software Support](mailto:support@rapidfiresoftware.net) with the connection type, app version and the exact error message. Omit personal information.

Copyright © 2026 Rapid Fire. All rights reserved. Third-party names and software belong to their respective owners.
