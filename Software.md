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
### Flight Controller Updating & Configuration

I strongly recommend referencing this guide: https://oscarliang.com/flash-update-betaflight/

**Step 1:** Open [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator/releases) and connect the drone's flight controller to your computer with a USB-C cable. The Betaflight Configurator software should automatically detect the connected flight controller.

**Step 2:** In the Betaflight Configurator, navigate to the `Firmware Flasher` tab on the left. Press the `Auto-Detect` button and this should automatically select the correct board for your FC. 

**Step 3:** Next, select the latest firmware version, and click `Load Firmware [Online]` to download the firmware. Then, click `Flash Firmware` to begin the update, ensuring not to disconnect the USB cable during this process or you could brick the Flight Controller (FC). It should only take a minute or two.

**Step 4:** After flashing, you should be able to connect by clicking the `Connect` button at the top right corner. When connecting for the first time after flashing, Betaflight will prompt you to apply custom defaults. Always select `Yes`. These defaults configure critical settings like gyro connection and motor pins specific to your Flight Controller.

**Step 5:** Under the [`Ports`](https://betaflight.com/docs/support/configurator/ports-tab), enable the `Serial Rx` toggle in the `UART2` row. This tells the flight controller that a receiver is connected to the UART 2 RX and TX traces. Press `save` in the bottom or top right corner, and the flight controller will reboot to register the settings and then connect again.

**Step 6:** Go to [`Receiver`](https://betaflight.com/docs/support/configurator/receiver-tab), and select the `CRSF` under the `Receiver Mode` drop-down. Now, turn on the radio. The transmitter and receiver with the same binding phrase should automatically connect, indicated by a solid light on the receiver and by "reception bars" on the controller's main screen. Try moving one of the sticks or toggling one of the switches, you hsould see the graph on the `Receiver` tab change. Once again, press the `save` and the flight controller will reboot and reconnect once more.  

**Step 7:** Go to [`Modes`](https://betaflight.com/docs/support/configurator/auxiliary-tab), and select the first row, and press the toggle button on the top left of the controller. Set the mode to `Arm`, ensuring that the drone will arm only when the switch is pressed into the controller. Next, choose the second row and toggle one of the toggle flick switches into the downwards position, and set this to `Horizon`. Choose the third row down and toggle the same toggle flick switch into the middle positon, and set this to `Angle`.

**Step 8:** Calibrate the accelerometer under [`Setup`](https://betaflight.com/docs/support/configurator/setup-tab), it is vital that the drone is placed on a flat surface for accurate calibration.

**Step 9:** Under [Motors](https://betaflight.com/docs/support/configurator/motors-tab), select the `DSHOT600` protocol, this is the protocol that our ESC uses. Try arming and testing the motors, ensuring that they spin in the same direction as the `QUAD X` motor configuration. If not (most likely), take note of which motors need to be reversed according to the `QUAD X` numbering convention. If needed, click on `Reverse Motor Direction` and follow the prompts on Betaflight to correct each motor's direction.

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

Step 5: Press the `Arm` switch, which is the one on the top left of the controller and gently increase the throttle until the drone is in a hover, then try to move the other sticks to fly it, and then gnetly reduce the throttle and press the `Arm` switch once more to disarm the drone.

Step 6: After landing the drone, ensure that the battery is charged or discharged to an appropriate voltage using the `Storage` mode on the charger.

## Further Reading & Resources
- [Joshua Bardwell](https://www.youtube.com/@JoshuaBardwell)
- [Oscar Liang](https://oscarliang.com)
- [ExpressLRS](https://github.com/ExpressLRS)
- [BetaFlight](https://github.com/betaflight)