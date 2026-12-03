# Objective

The objective of this project is to update and configure the Raspberry Pi for headless utilization in future home lab projects.

# Procedures

## Initializing

1. Established an SSH connection to the Raspberry Pi to inspect its existing configuration.

2. Ran system diagnostic commands to identify the current operating system, memory, storage, and hardware specifications.

   | Command | Purpose |
   |---|---|
   | `cat /etc/os-release` | Identifies the installed operating system and version |
   | `df -h` | Displays storage utilization in a human-readable format |
   | `free -h` | Displays available and utilized memory |
   | `hostname -I` | Displays assigned IP addresses |
   | `cat /proc/device-tree/model` | Identifies the Raspberry Pi hardware model |
   | `vcgencmd measure_temp` | Displays CPU temperature |
   | `vcgencmd get_throttled` | Identifies power and thermal throttling conditions |

3. Inspection resulted in the decision to replace the outdated operating system and switch to Raspberry Pi OS Lite to conserve system resources.

## Updating OS

1. Downloaded [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

2. Attempted to access the microSD card using the laptop's integrated SD card reader. Windows failed to recognize the storage device.

3. Performed troubleshooting using the following:
   - Windows Disk Management
   - Windows Device Manager
   - PowerShell hardware detection commands
   - Windows and manufacturer driver updates

4. Bypassed the integrated card reader using an external USB microSD card reader. Verified successful storage detection using Disk Management.

5. Utilized Raspberry Pi Imager to perform a clean installation, replacing Debian 10 (Buster) with Raspberry Pi OS Lite (64-bit), based on Debian 13 (Trixie).

6. Configured the following settings prior to writing the OS image:

   | Setting | Configuration |
   |---|---|
   | Device | Raspberry Pi 4 |
   | Operating System | Raspberry Pi OS Lite (64-bit) |
   | Storage | 32 GB microSD |
   | Hostname | Custom hostname configured |
   | Time Zone | America/Chicago |
   | Keyboard Layout | US |
   | Network | Wi-Fi |
   | SSH | Enabled |
   | Raspberry Pi Connect | Disabled |

7. Successfully wrote the OS image to the microSD card, inserted the card into the Raspberry Pi, and powered on the device.

## SSH Connection

1. Established a remote connection using Windows PowerShell.

   ```powershell
   ssh <username>@<hostname>.local
   ```

2. Accepted the SSH host key and authenticated using the configured user credentials.

3. Verified successful remote access through the Linux command-line interface.

4. Confirmed network connectivity and the assigned IP address.

   ```bash
   hostname -I
   ```

## System Updates

1. Refreshed the package repository index.

   ```bash
   sudo apt update
   ```

2. Identified 14 packages requiring updates.

   ```bash
   apt list --upgradable
   ```

3. Installed available package updates.

   ```bash
   sudo apt upgrade
   ```

4. Rebooted the Raspberry Pi and reestablished the SSH connection.

   ```bash
   sudo reboot
   ```

5. Verified that no additional package updates were available.

   ```bash
   apt list --upgradable
   ```

6. Verified the Raspberry Pi EEPROM bootloader and USB controller firmware were up to date.

   ```bash
   sudo rpi-eeprom-update
   ```

7. Inspected the current bootloader configuration.

   ```bash
   vcgencmd bootloader_config
   ```

## System Validation

Performed diagnostic checks to establish a baseline for future home lab projects.

| Component | Result |
|---|---|
| Hardware | Raspberry Pi 4 Model B Rev 1.1 |
| Operating System | Raspberry Pi OS Lite (64-bit) |
| Distribution | Debian 13 (Trixie) |
| Architecture | ARM64 |
| Installed RAM | 2 GB |
| Available RAM | 1.6 GiB |
| Storage Capacity | 32 GB |
| Root Filesystem Utilization | 14% |
| Available Root Storage | 24 GB |
| CPU Temperature | 34.5°C |
| Throttling Status | 0x0 - No throttling detected |
| Bootloader Firmware | Up to date |
| USB Controller Firmware | Up to date |
| Remote Access | Operational |

## DHCP Reservation

Pending configuration.

# Results

Successfully performed a clean installation of Raspberry Pi OS Lite, replacing the outdated operating system with a lightweight 64-bit Linux distribution.

Resolved SD card detection issues through hardware troubleshooting and implementation of an alternative card reader.

Established headless administration through SSH, installed available system updates, verified firmware status, and established a baseline of system health and resource utilization.

The Raspberry Pi is operational and ready for additional network configuration and future home lab projects.

## Skills Demonstrated

- Linux system administration
- Windows hardware and driver troubleshooting
- Operating system installation and configuration
- SSH remote administration
- Linux package management
- Firmware verification
- System health monitoring
- Technical documentation
