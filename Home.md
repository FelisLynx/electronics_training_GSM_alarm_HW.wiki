## Disclaimer
This project was created during electronic training course for my students. This project was not intended to be a finished functional prototype and was intended for educational purpose only. Consider it a demoboard to try out a microcontroller and practice with GSM modem and AT commands for people who make their first steps in electronics.

## Description
GSM alarm is using PIR sensor to detect motion and send SMS to predefined phone number.

Pir sensor - **HC-SR501**

GSM modem - **SIM800C**

Microcontroller - **STM32F030F4P6TR**

## Known issues and warnings
* There is no protection from rversing battery polarity. If you will revers polarity you will probably damage battary charge controller (IC5)
* There is no battery protection, so you can discharge it up untill brownout will reset the microcontroller, and it WILL definitely damage the battery
* There is no fuel gauge or ADC to measure battery state of charge 

## Firmware
[GSM alarm firmware](https://github.com/FelisLynx/electronics_training_GSM_alarm_FW)

## PIR sensor module modification for 3V3 operation
Pir sensor is built on BIS0001 IC which supports 3v3 operation, but the module has silicon diode to protect it against reversing power supply polarity, and as the it's a silicon diode there is a 0v7 voltage drop on it. It means if you apply 3v3 to the board - the IC will only get 3.3 - 0.7 = 2.6V which is not enough for it's operation, so diode must be removed. But you can leave LDO which causes no voltage drop:

![Assembled device](https://github.com/FelisLynx/electronics_training_GSM_alarm_HW/blob/master/images/PIR_modification.jpg)

## Additions to BOM
BOM_final.csv file contains parts you need to assembly the PCB, but not the whole device. If you want everything to look like on the pictures below you will also need:
* PCB standoff spacer M3 25mm (Female/Female) x 4pcs
* M3x10 screw x 8pcs
* Pigtail SMA Female Jack -> U.FL ([DigiKey pigtails](https://www.digikey.com/products/en/cable-assemblies/coaxial-cables-rf/456?FV=b5800b0%2Cb5c01e9%2Cffe001c8&quantity=0&ColumnSort=1000011&page=1&stock=1&pageSize=500))
* GSM antenna (pick freq for your region)
* HC-SR501 PIR sensor
* M2.5 x 12 screw x2
* M2.5 nut x2
* Female/Female Jumper Wires x3
* 18650 battery x1
* Obviously a Mini SIM card of your local operator x1

## How does it look like
![Assembled device](https://github.com/FelisLynx/electronics_training_GSM_alarm_HW/blob/master/images/Assembled.jpg)
![Assembled PCB without a lid](https://github.com/FelisLynx/electronics_training_GSM_alarm_HW/blob/master/images/PCB_no_lid.jpg)
![Lid](https://github.com/FelisLynx/electronics_training_GSM_alarm_HW/blob/master/images/Lid_only.jpg)
