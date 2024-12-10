### Hardware Required

- 1x Assembled Dylan - **remove the propellers for now** as they could cut your fingers off
- 1x Charged 4S LiPo Battery (>= 16V)
- 1x RadioMaster Pocket 
- 1x USB-C to USB-A or USB-C to USB-C depending on the needs of your computer

### Software Required
Please install the latest version of the following software:
- [EdgeTX Buddy](https://buddy.edgetx.org/)
    - To update the radio to the latest version of EdgeTX, the operating system on our radios
- [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator/releases)
    - To update the Flight Controller to the latest version of BetaFlight, the firmware running on the flight controller (FC)

## Updating & Configuration

### Part 1: Updating the Controller Software

> When troubleshooting, I strongly recommend referencing this guide to find alternative steps: https://oscarliang.com/flash-edgetx/#How-to-Update-EdgeTX

Step 1: Open [EdgeTX Buddy](https://buddy.edgetx.org/). Keeping the RadioMaster Pocket turned off, plug the USB-C cable into the top port.

Step 2: Select the latest firmware version and then under the radio model, select RadioMaster Pocket. Press the Flash via USB button to start the updating process.

* Connect to the STM31 Bootloader when prompted to connect
* If you're having trouble updating, follow this [guide](https://manual.edgetx.org/installing-and-updating-edgetx/having-trouble-updating)

Step 3: After the process is complete, unplug the radio from the computer.

## Part 2: Updating the Drone Receiver ELRS
> I strongly recommend referencing this guide when troubleshooting: https://www.expresslrs.org/software/updating/wifi-updating/

Step 1: Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the Device category drop-down select `Happymodel 2.4 GHz`, and in `Device`, select `HappyModel EP1/EP2 2.4GHz RX`. In `Flashing Method`, choose `WIFI`. Configure `Device options` as shown in the image below. Under `Flashing Options`, press the `BUILD` button and the building will commence.

<img src ="https://github.com/cornellmotionstudio/DylanDrone/raw/master/assets/expresslrsdylan.png?raw=true">

Step 2: After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

<img src="https://private-user-images.githubusercontent.com/24818707/290592256-5c64923c-d7c9-4743-b77b-54492822775a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzM3OTY1ODQsIm5iZiI6MTczMzc5NjI4NCwicGF0aCI6Ii8yNDgxODcwNy8yOTA1OTIyNTYtNWM2NDkyM2MtZDdjOS00NzQzLWI3N2ItNTQ0OTI4MjI3NzVhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDEyMTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMjEwVDAyMDQ0NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTNiN2NjOGNmN2UxMjkyNTlhMmQ1OTdmNDBkNTY2ZDk4Zjc0ZGIzMGI3MDQ3NDM5YmRhZGExMmUyM2U3MGE1ODUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.GjHfAkcVowN0ZUnY79R2JEk_4iF8Gz2HFA18nf13ewA">

Step 3: Plug in the battery to the drone, and wait for the lights on the receiver to start blinking rapidly. This should occur after approximately one minute, meaning the receiver is now in WiFi mode. With your computer, connect to the receiver's wifi network called `ExpressLRS` RX with network password `expresslrs`.

Step 4: Once the connection is successful, a webpage will pop up. Select the update menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, this is normal.

* If this webpage doesn't automatically op up for you, enter `10.0.0.1` as the browser address to get to this page

Step 5: Unplug the battery and then plug it back in, waiting another minute to connect to the receiver once more. Once connected, verify that the firmware version matches the one that was just flashed on it by connecting to the website again and checking the 'Firmware Rev.' on the homepage. Its number should match the release you selected on ExpressLRS. If not, repeat Steps 1-4.

Step 6: Under Binding Phrase, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. Press the `Save Changes` button and the receiver will reboot. You can now disconnect power, and the receiver updating and configuration are now complete.

### Part 3: Updating the Controller Transmitter ELRS
> I strongly recommend referencing this guide when troubleshooting for alternative steps: https://www.expresslrs.org/quick-start/transmitters/rm-internal/

**This is similar to the steps above for the ELRS receiver configuration.**

Step 1: Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the Device category drop-down select `RadioMaster 2.4 GHz`, and in `Device`, select `RadioMaster Pocket Internal 2.4Ghz TX`. In `Flashing Method`, choose `WIFI`. Under `Flashing Options`, press the `BUILD` button and the building will commence.

<img src ="https://github.com/cornellmotionstudio/DylanDrone/raw/master/assets/pocket.png?raw=true">

Step 2: After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

Step 3: Turn on the controller by holding down the power button for a few seconds. Then, press the `SYS` button on the controller and select the first item in the menu by pressing on the scroll wheel. It should contain something along the lines of `ExpressLRS`. Once in the menu, scroll down to the `Enable WIFI option`. With your computer, connect to the transmitters's wifi network called `ExpressLRS TX` using network password `expresslrs`.

[IMAGES OF THE REMOTE CONTROLLER DURING THIS PROCESS]

Step 4: Once the connection is successful, a webpage will pop up. Select the update menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, and this is absolutely normal.

* **Reminder:** If this webpage doesn't automatically op up for you, enter `10.0.0.1` as the browser address to get to this page

Step 5: Enter the `ExpressLRS` menu again, and verify that the firmware version matches the one that you built. If not, repeat Steps 1-4.

Step 6: Enable the WiFi once more with the `Enable WIFI option` and connect to it. Under `WiFi Connectivity' on the web page, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. **It is important that the transmitter and receiver's binding phrases match.** Press the `Save Changes` button and the receiver will reboot. While still in the ExpressLRS menu, toggle the `Model Match` option to `ON`.

### Part 4: Flight Controller Updating & Configuration 

> When troubleshooting, this guide can provide alternative ways for updating: https://oscarliang.com/flash-update-betaflight/

**Step 1:** Open [Betaflight Configurator]
(https://github.com/betaflight/betaflight-configurator/releases) and hold the button while connecting the USB C cable to your flight controller put it in DFU mode. 

[NOTE: DOES THIS FIRMWARE VERSION MATCH ALL FC MODELS? CHECK]

**Step 2:** In the Betaflight Configurator, navigate to the `Firmware Flasher` tab on the left. Press the `Auto-Detect` button and this should automatically select the correct board for your FC. **If auto-detection doesn't work, manually match the firmware to `Matek_F405TE`.**

**Step 3:** Next, select the latest firmware version, and click `Load Firmware [Online]` to download the firmware. Then, click `Flash Firmware` to begin the update, ensuring not to disconnect the USB cable during this process or you could brick the Flight Controller (FC). It should only take a minute or two.

**Step 4:** After flashing, you should be able to connect by clicking the `Connect` button at the top right corner. When connecting for the first time after flashing, Betaflight will prompt you to apply custom defaults. Always select `Yes`. These defaults configure critical settings like gyro connection and motor pins specific to your Flight Controller.

**Step 5:** Under the [`Ports`](https://betaflight.com/docs/support/configurator/ports-tab), enable the `Serial RX` toggle in the `UART2` row. This tells the flight controller that a receiver is connected to the UART 2 RX and TX traces. Press `Save` in the bottom or bottom right corner, and the flight controller will reboot to register the settings and then connect again.

**Step 6:** Go to [`Receiver`](https://betaflight.com/docs/support/configurator/receiver-tab), and select the `CRSF` under the `Receiver Mode` drop-down. Now, turn on the radio. The transmitter and receiver with the same binding phrase should automatically connect, indicated by a solid light on the receiver and by "reception bars" on the controller's main screen. Try moving one of the sticks or toggling one of the switches, you hsould see the graph on the `Receiver` tab change. Once again, press the `save` and the flight controller will reboot and reconnect once more.  

* Note: Battery needs to be plugged in already in order for your receiver to turn on
* Because of bugs, you may have to toggle `model match` off and on again to actually connect the board

**Step 7:** Go to [`Modes`](https://betaflight.com/docs/support/configurator/auxiliary-tab), and select the first row, and press the toggle button on the top left of the controller. Set the mode to `Arm`, ensuring that the drone will arm only when the switch is pressed into the controller. Next, choose the second row and toggle one of the toggle flick switches into the downwards position, and set this to `Horizon`. Choose the third row down and toggle the same toggle flick switch into the middle positon, and set this to `Angle`.

* Manually set the range of each module like the following:
![](https://github.com/cornellmotionstudio/DylanDronev2/blob/master/assets/unnamed.png?raw=true)



**Step 8:** Calibrate the accelerometer under [`Setup`](https://betaflight.com/docs/support/configurator/setup-tab), it is vital that the drone is placed on a flat surface for accurate calibration.

**Step 9:** Under [Motors](https://betaflight.com/docs/support/configurator/motors-tab), select the `DSHOT600` protocol, this is the protocol that our ESC uses. Try arming and testing the motors, ensuring that they spin in the same direction as the `QUAD X` motor configuration. If not (most likely), take note of which motors need to be reversed according to the `QUAD X` numbering convention. If needed, click on `Reverse Motor Direction` and follow the prompts on Betaflight to correct each motor's direction.

[May need to reorder motors depending on your flight controller and esc connection]

### PID Tuning

If you are experiencing instability when flying the drone, you may need to perform PID tuning on the flight controller.

## How to Fly

**Just send it** 🤙

> With that being said, it is important to be gentle, especially as these are being flown in an indoors enviornment! 

I recommend trying [LiftOff](https://www.liftoff-game.com), a drone simulator game. Also, [Joshua Bardwell's learning how to fly playlist](https://www.youtube.com/watch?v=SpuXqNakP2A&list=PLwoDb7WF6c8lCKhQOTy-Vb9LfW0VAIrTP&index=1&t=0s) is very good.

Step 1: Securely attach the propellers.

Step 2: Ensure that the battery is still relatively charged, securely mount it and plug it into the drone.

Step 3: Power on the controller, and verify that the drone and it are communicating.

Step 4: Put the toggle switch into either the `Horizon`, `Angle`, or `Acro` (toggle the switch to the up position), depending on which flight mode you would like, as outlined below:

- Acro: Absolute rate input, hardest to initially learn but most precise for serious piloting.
- Horizon: Most forgiving as drone will not roll over as the horizon stays decently level. Letting go, or centering the sticks returns the drone to level.
- Level: A bit more aggressive than Horizon.

Step 5: MODIFY.

Step 6: After landing the drone, ensure that the battery is charged or discharged to an appropriate voltage using the `Storage` mode on the charger.

## Further Reading & Resources
- [Joshua Bardwell](https://www.youtube.com/@JoshuaBardwell)
- [Oscar Liang](https://oscarliang.com)
- [ExpressLRS](https://github.com/ExpressLRS)
- [BetaFlight](https://github.com/betaflight)
