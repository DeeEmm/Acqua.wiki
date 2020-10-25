## What is Acqua?

The Acqua project is a data acquisition and processing system based on the Raspberry Pi and Arduino nano.

## How does it work?

- The Raspberry Pi acts as the Acqua master controller.
- The Arduino Nano(s) act as slave devices using the I2C network. 
- The Acqua controller is accessible and controllable via a web application.
- The Acqua controller acts as a data-logger and can perform both time and event based control functions.
- The Acqua controller is user programmable via the web interface and will work autonomously once programmed.
- Communication between the Acqua controller and Nano Nodes is carried out using a standard state > response API protocol. 
- This API is available as 'boiler-plate' code that can be integrated into ANY Arduino project.
- This makes the slave system user extensible and gives the ability for nodes to be created to interface to practically anything. 

## What is it used for?

The original idea for the project was in the context of an automated aquarium controller, but by using generalised descriptors the program can be used as a datalogger or simple programmable controller for any system requiring automation. This includes systems like home automation, irrigation, aquariums, aquaponics, motorsport, experimental systems, in fact anywhere where a simple user programmable datalog / control system is required. 

The extensibility of the system allows quick integration of any kind of device and includes wide capabilities as standard. This can make for quick *in-the-field* deployment where required.

## Why is this better than other data loggers?

Other data loggers just log data. Acqua is not *just* a data logger, it is also a data *processor*, it is able to perform control actions based on the data it receives. This means that it is able to provide real time responses to changes in data. Control actions are triggered by event based criteria using an *if-this-then-that* style interface, or by time based criteria using a simple CRON style interface.

## So why wouldn't I just use a PLC or other style of dedicated controller?

The Acqua system is designed to be a low cost, easy to deploy, easy to maintain system. PLC based systems are generally high cost and require specialists to deploy and maintain. The control aspect of the Acqua is not meant to be a PLC replacement as it can only undertake simple control tasks and certainly does not meet the strict reliability requirements, but it does make PLC like control accessible to the maker / hacker and DIY communities at a fraction of the cost.

Other simple control devices such as the Arduino are programmed and then deployed meaning that to change how the device operates it is required to be re-programmed. This means that on-the-fly changes are not easily possible. 

The Acqua system provides a web application interface that can act as a permanent control interface allowing on-the-fly changes to control criteria as well as real-time monitoring. 

## Why use the I2C network? It is only transmits less than 1 metre!

I2C is a localised control network designed for communication between system components. 'System' in this context really means communication between components in the same device (originally devised to be on the same PCB). I2C is easy and simple to implement as it is only a two wire system, which allows devices(nodes) to be easily added to the system as the only requirement is that they each have a unique address. This is easily achievable by the end user and to some extent makes the system plug-and-play, which then makes the system very accessible. 

We have surmised that in most cases nodes will be installed locally to the Acqua controller as their primary role is simply to act as an interface between the field device and controller. Where sensors are mounted further away it may be possible for longer connections between the sensor and node instead of between the node and controller. In cases where this is not feasible, longer transmission distances are easily achieved by using a RS485 converter. RS485 converters are a cheap non-configurable device, again making setup plug-and-play.

## I'm sold. When will it be ready?

At the moment Acqua is at the very beginning of its development. An [Alpha-release](https://github.com/DeeEmm/Acqua/projects/1) project has been established with the goal of providing the basic working backbone that the beta project can then build upon. I am hoping to get the alpha project completed and be well into the beta development by the end of 2020. This may happen faster if other contributors get on board. This puts the initial release candidate somewhere in early to mid 2021.

## How can I help?

If you want to contribute you can either get involved in the main Acqua controller development or you can develop a node.

Node development is simply integrating our API code into the nano and joining it to whatever function the nano is performing. You can easily do this to existing nano libraries, or write your own from scratch. You can find an outline of the node API on the Node API page. This document explains the operation of the boilerplate node API code and how to integrate it into your nano project. 

A collection of functional nano nodes is maintained here in the repository so that others can quickly download and deploy what they need. The node collection is also a good starting point for anyone who wants to understand how the Node API code is integrated. The BMPE280 Node is a good starting point as it integrates multiple data sources in one node.

## Can I make a donation?

Whilst many other projects seems to be fuelled by donations I'm fuelled by the challenge and the love of coding. 

If you find Acqua to be of use, please pay-it-forwards with a random act of kindness.

## Project contacts

If you need to get in touch, please feel free to email me at deeemm@deeemm.com  
or catch me on the Acqua Discord channel: [https://discord.gg/3kXX4f4](https://discord.gg/3kXX4f4)