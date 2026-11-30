```{=html}
<p align="center">
```
`<img src="assets/amos-strike-screen-sharing.png" alt="AMO-STRIKE PRO" width="100%">`{=html}
```{=html}
</p>
```
```{=html}
<h1 align="center">
```
AMO-STRIKE PRO
```{=html}
</h1>
```
```{=html}
<h3 align="center">
```
ADVANCED ANDROID CONTROL & SECURITY TOOLKIT
```{=html}
</h3>
```
```{=html}
<p align="center">
```
Explore • Connect • Control
```{=html}
</p>
```

------------------------------------------------------------------------

## Overview

**AMO-STRIKE PRO** is an Android device management and cybersecurity
toolkit designed to bring device connectivity, screen sharing, device
information, application management, file operations, and other Android
interaction capabilities into one unified platform.

It is intended for Android enthusiasts, developers, and cybersecurity
professionals exploring Android device functionality and conducting
authorized mobile security testing.

## Features

-   **Wireless Connectivity** --- Connect to Android devices over a
    wireless network.
-   **QR Screen Sharing** --- Pair through Android Wireless Debugging QR
    codes and launch screen mirroring with scrcpy.
-   **Device Information** --- Retrieve information from connected
    Android devices.
-   **File Management** --- Browse and manage files on connected
    devices.
-   **Application Management** --- View and manage installed
    applications.
-   **Screen Capture** --- Capture screenshots and record device
    screens.
-   **ADB Shell** --- Interact with Android through a command-line
    shell.
-   **Connection Management** --- Manage device connections and related
    services.

## Requirements

-   Linux operating system (Kali Linux recommended)
-   Python 3
-   Android Debug Bridge (ADB)
-   scrcpy
-   Android device with Developer Options enabled
-   Wireless Debugging support for QR-based pairing
-   Computer and Android device connected to a network that allows them
    to communicate

## Installation

Clone the repository:

``` bash
git clone https://github.com/YOUR-USERNAME/AMO-STRIKE-PRO.git
cd AMO-STRIKE-PRO
```

Install Python dependencies:

``` bash
pip install -r requirements.txt
```

Install ADB and scrcpy using your Linux distribution's package manager
if they are not already installed.

## Usage

Start AMO-STRIKE PRO:

``` bash
python3 amo-strike.py
```

Connect your Android device and choose an operation from the interface.

### QR Screen Sharing

1.  Open **Developer Options** on your Android device.
2.  Enable **Wireless Debugging**.
3.  Launch **QR Screen Mirror** in AMO-STRIKE PRO.
4.  Open the QR pairing option from the Wireless Debugging screen on
    Android.
5.  Scan the QR code displayed by AMO-STRIKE PRO.
6.  Once pairing and connection complete, scrcpy launches the screen
    mirror.

## Project Structure

``` text
AMO-STRIKE-PRO/
├── amo-strike.py
├── requirements.txt
├── README.md
├── assets/
│   └── amos-strike-screen-sharing.png
├── connection/
├── config/
├── core/
├── interface/
├── modules/
├── utils/
├── installer/
├── logs/
├── downloads/
├── recordings/
└── screenshots/
```

## Purpose

AMO-STRIKE PRO brings Android device interaction and management
functions together in a single interface. It is developed as a practical
learning and development platform for understanding Android
connectivity, device operations, and mobile security workflows.

## Responsible Use

Use AMO-STRIKE PRO only with devices you own or have explicit permission
to access and test. The project is intended for education, development,
device administration, and authorized security testing.

## License

See the [LICENSE](LICENSE) file for licensing information.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}AMO-STRIKE PRO`</strong>`{=html}`<br>`{=html} CONTROL •
CONNECT • EXECUTE
```{=html}
</p>
```
