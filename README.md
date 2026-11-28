# BHI385 5V Breakout Board
<p align="center">
  <img src="images/pcb-3d-top.png" height="250">
  <img src="images/pcb-3d-bottom.png" height="250">
</p>

## Overview

Custom BHI385 smart sensor breakout board designed in KiCad for motion sensing, with onboard power management and voltage level translation.

## Hardware Features

* Bosch BHI385 smart sensor with integrated accelerometer and gyroscope
* AP2112K-3.3 and AP2112K-1.8 voltage regulators
* TPS2113A power multiplexer
* LM66100 ideal diode
* PCA9306 bidirectional I2C level translator
* SN74LVC1T45 interrupt signal level translator
* 3.3 V I2C and interrupt interfaces
* Dual Qwiic connectors and 5-pin header
* Configurable I2C address and pull-up resistors

## PCB Specifications

|Parameter|Specification|
|-|-|
|PCB layers|2|
|PCB thickness|1.6 mm|
|Input voltage|5 V / 3.3 V via Qwiic|
|Operating voltage|1.8 V|
|Design software|KiCad|

## PCB Layout

<p align="center">
  <img src="images/pcb-layout.png" width="80%">
</p>

## Schematic

<p align="center">
  <img src="images/schematic.png" width="100%">
</p>

