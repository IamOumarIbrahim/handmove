<div align="center">

# HANDMOVE

**Cross-platform desktop and terminal controller for the Hiwonder uHand UNO robotic hand over Bluetooth LE and serial UART.**

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-black)
![Language](https://img.shields.io/badge/Python-3.10%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

<img src="assets/hero.svg" alt="handmove overview" width="800">

</div>

## What it does

- **Bluetooth control:** Connects wirelessly to the robotic hand.
- **3D visualization:** Renders real-time joint movements in OpenGL.
- **Dual interfaces:** Supports both graphical and terminal modes.
- **Preset poses:** Triggers built-in gestures and animation sequences.
- **EEG bridge:** Decodes headset signals to control finger servos.

## Quick start

```bash
git clone https://github.com/IamOumarIbrahim/handmove.git
cd handmove
pip install -r requirements.txt
python main.py --gui
```

## Usage

Select the interface mode and connection transport from the main launcher.

| Command or Flag | Action | Default |
|---|---|---|
| `python main.py --gui` | Launch the graphical interface with the 3D hand model | Interactive prompt |
| `python main.py --cli` | Launch the menu-based terminal controller | Interactive prompt |
| `python main.py --gui --eeg` | Open the graphical interface alongside the EEG Bridge panel | Disabled |
| `--sim` | Enable offline simulation mode without physical hardware | ✘ |
| `--transport <mode>` | Select connection transport (`ble` or `serial`) | `ble` |
| `--port <port>` | Serial communications port for USB-to-TTL adapter | n/a |
| `--baud <rate>` | Serial baud rate / Bd | `9600` |

<details>
<summary>Bluetooth LE protocol and command mapping</summary>

The table below outlines the ASCII commands transmitted over the BLE UART service for each joint channel.

| Channel | Servo Joint | Angle Range / deg | BLE Command |
|---|---|---|---|
| 1 | Thumb | 0 to 180 | `A<angle>$` |
| 2 | Index | 0 to 180 | `B<angle>$` |
| 3 | Middle | 0 to 180 | `C<angle>$` |
| 4 | Ring | 0 to 180 | `D<angle>$` |
| 5 | Pinky | 0 to 180 | `E<angle>$` |
| 6 | Wrist and base | 0 to 180 | `F<angle>$` |

Peripherals also accept ASCII commands:
- RGB LED color: `G<r>$`, `H<g>$`, `I<b>$`, followed by `J$`
- Fixed buzzer tone: `Z1$` (start) and `Z0$` (stop)

</details>

<details>
<summary>Serial UART hardware wiring and EEG Bridge</summary>

### Serial UART transport
When using `--transport serial`, connect a dedicated USB-to-TTL adapter to the hand UART pins on the Arduino shield:
- Adapter RXD to IO12 (hand TX)
- Adapter TXD to IO10 (hand RX)
- Adapter GND to shield GND

Do not connect directly to the standard Arduino Uno USB programming port for command execution.

### EEG Bridge setup
Install additional dependencies to enable brain-computer interface decoders:

```bash
pip install -r requirements-eeg.txt
python main.py --gui --eeg
```

The bridge supports OpenBCI via BrainFlow, Lab Streaming Layer (LSL), replay of recorded sessions, and external UDP JSON streams on port 5005.

### Windows installer
A standalone setup package is available from the [v1.3 release](https://github.com/IamOumarIbrahim/handmove/releases/download/v1.3/HANDMOVE-Setup-v1.3.exe). To rebuild the installer, run `installer/build-release.ps1` using Inno Setup.

</details>

## License

Released under the [MIT License](LICENSE).
