# **MiniQuad0** - Betaflight Build

This directory contains the custom betaflight build and target config file for MiniQuad0.

Use [betaflight's web app](https://app.betaflight.com/) to configure betaflight after flashing.

## **IMPORTANT NOTE**
This build is for MPU6500 and an ELRS Receiver ONLY. I will update this with the correct full build once I receive the PCB after ensuring everything works on my system and test quad.

## How to flash
- Hold boot button on the MCU
- Connect the MCU to your PC
- You should see a new storage device. Copy paste the `.uf2` firmware file from this directory into the storage device. Wait for the operation to complete and then unplug the MCU from your PC
- Go to [betaflight's web app](https://app.betaflight.com/), connect the MCU to yout PC again and click connect. Choose the COM port of your MCU.
- Done!

## What to expect
- The IMU (MPU6500) should work directly
- Motors should work
- Receiver should work after enabling serial RX in the ports tab on the uart port.

Checkout the [betaflight wiki](https://betaflight.com/docs/wiki) to fix any issues or know more about configuring betaflight.