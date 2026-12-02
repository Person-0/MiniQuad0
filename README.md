# **MiniQuad0**
Tiny Brushless Quadcopter, smaller and simpler version of Quad0.<br>
Custom flight controller with self-assembly in mind.

<img src="assets/fcImg.png" width="512px">
<img src="assets/render1.png" width="512px">
<img src="assets/render2.png" width="512px">

## What is this?
**MiniQuad0** is a brushless quadcopter flight controller that is supposed to be easier to self-assemble using a SMD rework station (hot air gun) or hotplate. The reason why I made this is because Quad0 was made using jlcpcb parts which are either not available in my region (India) or cost too much to order, and, getting PCBA from jlcpcb gets a quote of >100$ ontop of which custom duties would be levied (which would be no less than 30% of the total). Hence, this board uses parts which can be locally sourced and self assembled with no custom duties.

It has the following specs:
- LSM6DSO Accelerometer / Gyroscope
- XIAO RP2350 Microcontroller
- BMP280 barometer
- HMC5883L (breakout, optional) magnetometer
- PinHeaders (2.54mm) for all connections
- Mounting dimensions same as [this power distribution board](https://quartzcomponents.com/products/pdb-xt60-5v-12v-power-distribution-board-with-bec) to stack them on-top of each other.

The quad that I am building using this flight controller board has the following specs:
- 5" Custom made, 3d-printed frame
- RS2205 2300kV Brushless Motors
- Cyclone BLHeli_S 35A ESC
- 1300mAh 3s LiPo battery
- 5045 bullnose propellers (2blade, dalprop)
- Radiomaster XR1 ELRS Receiver

## Flight Controller PCB
> All the KiCAD files are available in [**/PCB/MiniQuad0/**](./PCB/MiniQuad0/) <br>
> The exported gerber file is available in [/PCB/](./PCB/) as [gerber.zip](./PCB/gerber.zip)

The PCB has a 4 layer stackup: `Signals - Ground Plane - Power Plane - Signals`, with 2.54mm PinHeader connectors for motors and the optional magnetometer. Unused GPIOs have solder pads on the underside of the board.
<img src="assets/pcbschempreview.png" width="512px">
<img src="assets/pcbpreview1.png" width="512px">
<img src="assets/pcbpreview2.png" width="512px">
<img src="assets/pcbpreview3.png" width="512px">

## Custom Frame
> All the `.step` files are available in [**/CAD/exports**](./CAD/exports/) <br>
> The fusion `.f3z` file is available in [**/CAD/**](./CAD/)

![frameFull](assets/frameFull.png)

## Firmware
The firmware is split into two different parts:
- Custom test firmware (made using Pico C/C++ SDK): [**firmware/pico2_test**](./firmware/pico2_test/)
    - This is made for testing all the connected electronics before flashing betaflight. It ensures that any problem encountered is with the hardware instead of the custom betaflight build firmware.
    - Checkout the mentioned directory's README to know more about how it works, how to use it.
- Custom Betaflight build: [**firmware/betaflight**](./firmware/betaflight/)
    - Custom [betaflight](https://github.com/betaflight/betaflight/) build
    - Prebuilt `.uf2` file is available in the same directory
    - Target [**config.h**](./firmware/betaflight/config.h) is modified from the official [RASP/PICO2_2350A/config.h](https://github.com/betaflight/config/blob/master/configs/RASP/PICO2_2350A/config.h)

## Bill Of Materials
The [**BOM.csv**](./bom.csv) file is available in the repository.
Total cost comes out to be `~152.27 USD` or `13,843 INR`.

## Ordering
- The PCB is a 4 layer PCB with dimensions `38.52mm` x `51.25mm`. The gerber file is available in [/PCB/](./PCB/) as [gerber.zip](./PCB/gerber.zip).
- You can use any PCB fab service (eg. [jlcpcb.com](https://jlcpcb.com/)), I will be using [lioncircuits.com](https://www.lioncircuits.com/) since it has a reasonable price, fast turnover and the added benefit of avoiding customs duties since it's based in India.
- All other components have their product links in the [BOM.csv](./bom.csv) file.

---

# Assembly Instructions

> Note that these instructions will be updated after I recieve my PCB and build the quad myself. Currently the firmware part is only for a test quad build I'm doing before the PCB arrives which has different components from what the actual project will be using. If you do not know what you're doing, please do not attempt to follow the instructions directly until I receive my PCB and update this accordingly to ensure everything works properly.<br>
> Currently I'm just using a MPU6500 breakout for an IMU and a Pico 2 full size devboard with direct connections and no PCB.

## Flight Controller PCB

- Prepare all the required tools and the components that need to be soldered. Ensure everything you will ever need is nearby within your reach to avoid mishaps during soldering.
- You **will** need an SMD rework station (hot air gun) to solder the IMU, barometer and the XIAO rp2350 MCU so do not try to do that with a soldering iron.
- Solder all the SMD components first with proper care. You can use this [youtube video by sparkfun](https://www.youtube.com/watch?v=It2eLGzGm_I) as a soldering guide for SMD components.
- Now solder the XIAO rp2350 MCU directly onto the boards (no headers) using the castellated vias. You can use this [youtube video by sparkfun](https://www.youtube.com/watch?v=rGvvwXrv310) as a soldering guide for castellated vias (exactly what we need to do).
- Finally solder all the through hole stuff (PinHeaders)
- Do this only if you're using a receiver that works with 3.3v signal (the one I am using does, normal ELRS receivers should, but please confirm this with your receiver. My radiomaster XR1 powers using 5V but has 3.3V signal logic level): Short the receiver pads as written on the underside of the board (J22, J23 solder pads) using solder.
- Finished! You can connect the ESC servo connectors to the Motor output PinHeaders. You may also solder the magnetometer if needed.

## Quad build

### Frame
- Download all the `.step` files in [CAD/prints](./CAD/prints)
- Slice them in a slicer of your choice (I used the stock Anycubic slicer for my Cobra X)
- Now if you have stuff like `PA6-CF (Carbon-Fiber Nylon)` or `PETG-CF` go ahead and print everything in that, otherwise:
    - Print the Main frame body (top, bottom) in PETG (you may use PLA but PETG will not break as easily as PLA in crashes and since the arms are tightly joined together it should not have a great effect on gyro noise).
    - Print the remaining stuff (drone arms) in PLA since it does not flex and is stiff. This helps with gyro noise reduction.

### Electronics
- Ensure you properly followed all steps mentioned in the Flight Controller PCB section before continuing below.
- Test the power distribution board using a multimeter to ensure it's working as intended. Solder the male XT60 connector onto the board.
- Test the flight controller PCB using the test firmware (more on this in the [firmware/pico2_test](./firmware/pico2_test/) directory) after connecting the receiver. Don't flash betaflight yet.
- Note that the battery indication will not work yet, since it requires the battery VBAT to be connected to the board. This will be done later while building the quad.

### Build
- Attach the motors and ESC to the arms. Use zipties to secure ESCs in place.
- Solder the motors to the ESCs. Do not cover the solder joints yet, as you might need to reverse the motor's direction by swapping 2 wire connections.
- Insert the Screw (Arm -> Main frame bottom body) for all 4 arms to hold them in place. Screw the nuts for the inner screws only.
- Slide the power distribution board into the mounting rod in the main frame bottom body. Connect the ESCs to **Vin** and **GND** appropriately. Solder wires from the power distribution board's BEC (**5V** and **GND**) with free ends for connecting to the flight controller. Solder another single wire to any pad that is connected to VBAT, battery's raw power (+) terminal. 
- Slide the flight controller PCB onto the same mounting rod, but with a vertical separator with enough clearance to prevent unwanted connections or shorts from the flight controller and power distribution board. Solder the **5V** and **GND** from the power distribution board's BEC to the Power connections on the flight controller using the previously left wires. Solder the VBAT wire to the VBAT pad next to the MCU on the flight controller.
- Attach the ESC servo connector to the motor connectors in the flight controller, solder the receiver to the flight controller board using the reciever connectors.
- Add the Main frame top body placing the mounting holes in the outer motor arm screws which we have not yet screwed nuts into, screw the nuts for the outer arm screws to secure the top body in place.
- Do not add propellers yet. Connect the battery and verify whether all the motors beep properly, and that the flight controller booted. Connect/pair the transmitter and test the motors.
- If everything works fine, flash betaflight (more on this in the [firmware/betaflight](./firmware/betaflight/) directory) and test all stuff again.
- If a motor spins in the opposite direction, swap any two wire connections. Ensure that you add heatshrinks or electrical tape for all the exposed solder joints to prevent accidental shorts.
- Now you're good to go! Add the propellers keeping the directions (CW/CCW) in mind and
- Fly!! you can configure betaflight according to your needs :D

## Credits
- [betaflight](https://betaflight.com/): free, open-source flight control software for every kind of drone.
- [Optimunn/mp92plus](https://github.com/Optimunn/mp92plus/): really cool MPU9250 (MPU6500) driver for Pico C/CPP SDK using I2C or SPI.
    - [MIT License](https://github.com/Optimunn/mp92plus/blob/main/LICENSE.md)
    - [located here in the test firmware](./firmware/pico2_test/libs/mp92plus/).

## 😼💖