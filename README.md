# SSBT

## Overview

SSBT is a Bluetooth controller adapter for **Super Station One**. It also works with the original PlayStation (PS1). Plug SSBT into a controller port to play PS1 games with a Bluetooth controller. No console modifications are needed.

New to SSBT? Start with [First-time pairing](#first-time-pairing).

## Features

- **Wireless connectivity:** SSBT supports Bluetooth Classic and Bluetooth Low Energy (BLE). Use the pairing button on SSBT to start pairing.
- **Game controls:** Use the D-pad, face buttons, shoulder buttons, Start and Select.
- **Status indicators:** Red and blue LEDs show when SSBT is searching for a controller and when it is connected.

## Quick start

### First-time pairing

Put SSBT into pairing mode first, then put your controller into pairing mode. The red and blue LEDs mentioned below are on SSBT.

1. **Plug in SSBT.** With the console turned off, plug SSBT into **controller port 1** on the front of the console. Leave the controller off for now.
2. **Turn on the console.** Wait for the LEDs on SSBT to light up. Do not hold down any buttons on SSBT while the console starts up.
3. **Press and hold the pairing button on SSBT.** Hold the pairing button (BOOT) for about 2 to 3 seconds. **Release the button when the blue LED first changes from solid to flashing rapidly.** Once you release the button, SSBT enters pairing mode. The blue LED pulses as SSBT searches for a controller.
4. **Put your controller into Bluetooth pairing mode.** Bring the controller close to SSBT. If it has multiple wireless modes, select Bluetooth. Follow the controller's manual to press the pairing button or button combination until the controller signals that it is in pairing mode. You do not need to press the button on SSBT again or use a phone or computer.
5. **Check the connection.** Release the buttons on your controller. When the **red LED turns off and the blue LED stays solid** on SSBT, the controller is connected.
6. **Start playing.** Press Start when prompted on the game's title screen. Use the D-pad to move through the menu, then press the button shown on screen to confirm your selection. If the menu responds, you're ready to play.

## LED indicators

| When | LEDs on SSBT | What to do |
| --- | --- | --- |
| You first press and hold the pairing button | The blue LED briefly lights up solid. | Keep watching the blue LED. A solid light at this stage does not mean the controller is connected. |
| After holding the button for about 2 to 3 seconds | The blue LED changes from solid to rapid flashing for the first time. | **Release the pairing button on SSBT.** |
| SSBT is searching after you release the button | The red LED is on and the blue LED pulses. | Put your controller into Bluetooth pairing mode. |
| The controller is connected | The red LED is off and the blue LED stays solid. | Test the buttons in a game. |

## Technical specifications

| Item | Specification |
| --- | --- |
| Compatible consoles | **Super Station One** and the original PlayStation (PS1) |
| Connection | External adapter, one PS1 controller port |
| Bluetooth | Bluetooth Classic (BR/EDR) and Bluetooth Low Energy (BLE) |
| Processor | ESP32, 160 MHz |
| Firmware profile | HW1 PlayStation |
| Build environment | ESP-IDF 5.5.4 |

## Documentation

- [Build and flash guide](docs/build-and-flash.md): Use prebuilt firmware, build from source and verify the installation.
- [BlueRetro web configuration manual](https://github.com/darthcloud/BlueRetro/wiki/BlueRetro-BLE-Web-Config-User-Manual): Configure outputs and button mappings.

## Credits and license

SSBT is based on [BlueRetro](https://github.com/darthcloud/BlueRetro) by Jacques Gagnon and contributors. Thanks to the BlueRetro community for their work. SSBT adapts the firmware configuration and connection indicators for an external PS1 adapter.

SSBT is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for the full text and [NOTICE](NOTICE) for upstream revisions, project changes and third-party notices.
