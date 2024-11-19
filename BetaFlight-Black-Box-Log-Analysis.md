How to analyze BetaFlight Black Box logs on Dylan.

Here is a presentation about the process and results behind analyzing a few Betaflight Black Box logs on Dylan:
https://cornell.box.com/s/j3ekegidhy0s2wui5ospf09gnyaysccz

Required Software (download the latest version):

- [BetaFlight Configurator](https://github.com/betaflight/betaflight-configurator/releases/latest): To clear the flash where the Black Box Logs are stored & configure Dylan to setup BetaFlight black box logging.

- [BetaFlight Black Box Viewer](https://github.com/betaflight/blackbox-log-viewer/releases): To view and export BetaFlight Black Box Logs as a `.csv` file for further analysis

### Flight Controller Setup

Open up BetaFlight Configurator, then plug a USB-C cable into Dylan's FC(flight controller) and your computer. BetaFlight Configurator should automatically recognize Dylan.

Plug a USB-C cable into Dylan, and open the "Blackbox window" to ensure the settings are configured as per the image below:

<img width="1470" alt="Screenshot 2024-03-09 at 16 58 20" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/9caed9a5-7aa4-4838-b38d-6ecfaf024fe5">

The following guide is a good reference for finishing up the configuration of the drone:
https://oscarliang.com/blackbox/

### Black Box analysis:

With a .csv of the Black Box exported, the following Jupyter notebook can be used for analysis of Black Box logs: https://github.com/MotionStudioCornell/DylanDrone/blob/master/blackbox/BlackBoxAnalysis.ipynb

In the case of the Jupyter Notebook above, the following .csv file was analyzed:
https://github.com/MotionStudioCornell/DylanDrone/blob/master/blackbox/3D_Printed_Runaway.csv

In addition to the `3D_Printed_Runaway.csv`, the following files were also obtained and analyzed in the presentation [linked above](https://cornell.box.com/s/j3ekegidhy0s2wui5ospf09gnyaysccz):

- Flight 1 
  - Video link: https://www.youtube.com/watch?v=-t90hSe0om0
  - `.csv` file: https://github.com/MotionStudioCornell/DylanDrone/blob/master/blackbox/Flight1.csv
- Flight 2
  - Video link: https://www.youtube.com/watch?v=sp4y3F6Y0v8
  - `.csv` file: https://github.com/MotionStudioCornell/DylanDrone/blob/master/blackbox/Flight2.csv
- Flight 3
  - Video link: https://www.youtube.com/watch?v=JWb70xqdcfU
  - `.csv` file: https://github.com/MotionStudioCornell/DylanDrone/blob/master/blackbox/Flight3.csv

