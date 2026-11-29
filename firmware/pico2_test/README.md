# **MiniQuad0** - Test Firmware

This is test firmware for MiniQuad0. It is currently WIP and will be updated as I build the quad.

## Current Features

Currently, It has the following features:

- ELRS Receiver Read
- MPU6500 Read

## Modifications

You can comment out the following stuff in [mq0test.c](./mq0test.c):
- `elrsSetup()`, `elrsStuff()` -> disable receiver reading
- `setup_imu()` if statement block and line `75` to line `81` -> disable MPU6500 reading

## Planned Stuff

I plan on adding support for LSM6DSO, BMP280, HMC5883L after I recieve the PCB and Motor ESC control via the receiver inputs after I test everything with betaflight.

I also plan on making this a full fledged quadcopter flight control software instead of just test firmware but that will be done after the quad flies using betaflight.

## Compiling / Running the code

This *should* be fairly easy using [VS Code](https://code.visualstudio.com/).

- Install the [Raspberry Pi Pico extension](https://marketplace.visualstudio.com/items?itemName=raspberry-pi.raspberry-pi-pico)
- Directly open the firmware folder
- The extension auto downloads required dependencies and toolchain
- Use the `Compile` or `Run` button at bottom right to Compile the code or Run it respectively. You will need to hold the boot button on the MCU while plugging it into your PC before running/flashing the firmware.
> Make sure that the board selected matches with what you have, as code compiled for Pico (RP2040) will not run on Pico 2 (RP2350) and vice versa.

Also See:
- [Getting started with C/C++ development with Raspberry Pi Pico-series and other
Raspberry Pi microcontroller-based boards](https://pip-assets.raspberrypi.com/categories/610-raspberry-pi-pico/documents/RP-008276-DS-1-getting-started-with-pico.pdf)
- [Raspberry Pi C/C++ SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html)