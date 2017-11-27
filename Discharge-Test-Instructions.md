# Instructions for Battery Discharge Test
## Tools
* Workbench PSU
* Voltcraft xxx Handheld Multimeter (todo: type number)
* Voltcraft USB data cable
* Voltcraft Multimeter PC software (todo: link)
* Battery Tester
* Load Resistors
* Fully Charged Battery Pack
* [Discharge Test Record Template](https://github.com/legokor/UPRA-EPS/wiki/Discharge-Test-Record-Template)

## Measurement Steps
### 1. Set the Load Current with resistors

Adjust the load current according to the current consumption of the complete system:

I<sub>LOAD</sub> = I<sub>max</sub> + MARGIN

* I<sub>max</sub>: maximum current consumption of the complete system
* MARGIN: 10% margin on the current consumption
* I<sub>LOAD</sub>: load current during test: I<sub>LOAD</sub> = I<sub>max</sub> * 1.10

Set the current with the load resistors:

I<sub>LOAD</sub> = 2.5V / R<sub>LOAD</sub>

Check the current:
1. Connect the multimeter to "Amper-Meter Connection"
2. Connect the Workbench PUS to the place of the battery pack


### 2. Connect the Voltcraft xxx Handheld Multimeter to PC
1. Connect the multimeter to PC via Voltcraft USB-data cable
2. Launch Voltcraft software
3. Pair the multimeter with the software
4. Set multimeter to Voltmeter mode
5. Set log period to 5 minutes

### 3. Connect the battery pack to the Battery Tester

DO NOT CLOSE THE CIRCUIT YET!

### 4. Connect the Voltcraft xxx Handheld Multimeter to battery pack

### 5. Start logging in Voltcraft PC software

### 6. Close the circuit

### 7. Continue the measurement until discharge

### 8. Save the log in Voltcraft PC software

The software will generate an .xml file with timestamp and voltage data. Use this log to generate battery characteristics diagram.

## Documentation

Use the [Discharge Test Record Template](https://github.com/legokor/UPRA-EPS/wiki/Discharge-Test-Record-Template) for documentation.



