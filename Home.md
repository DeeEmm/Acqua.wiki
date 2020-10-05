Welcome to the Acqua wiki!

## What is Acqua?

The Acqua project is a data acquisition and processing system based on the Raspberry Pi and Arduino nano.

## How does it work?

- The Raspberry Pi acts as the Acqua master controller.
- The Arduino Nano's act as slave devices using the I2C network. 
- The Acqua controller is accessible and controllable via a web application.
- The Acqua controller acts as a data-logger and can perform both time and event based control functions.
- The Acqua controller is user programmable via the web interface and will work autonomously once programmed.
- Communication between the Acqua controller and Nano Nodes is carried out using a standard state > response API protocol. 
- This API is available as 'boiler-plate' code that can be integrated into ANY Arduino project.
- This makes the slave system user extensible and gives the ability for nodes to be created to interface to practically anything. 

## What is it used for?

The original idea for the project was in the context of an automated aquarium controller, but by using generalised descriptors the program can be used as a datalogger or simple programmable controller for any system requiring automation. This includes systems like irrigation, aquariums, aquaponics, motorsport, experimental systems, in fact anywhere where a simple user programmable datalog / control system is required. 

The extensibility of the system allows quick integration of any kind of device and includes wide capabilities as standard. This can make for quick in the field deployment where required.

