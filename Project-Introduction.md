Welcome to the TrainControl wiki!

# Model Train control via Wifi / ESP32 modules

The general topic is to embed ESP32 modules in model trains (scale O or HO). These 
modules are used to remotely control the locomotive for speed , direction and light.
The actual implementation is performed on O scale models of the LouisRoussy brand see: [About Louis Roussy trains](http://www.train-jouet.com/lr/lr_en_0.html)

# Project Phases
## Embedded software and HMI aka Proof of Concept

For the locomotive, the ESP32 is embedded inside and the software is controled through WiFi and UDP messages. The messages are commands such as:
* Set power level
* Change direction (forward / Backward)
* Control light
And obviously the set of commands can easily be extended

### Why UDP ?
The power supply of the module will be eventually lost, and the module reboot. When this occur a classical socket based connection is quite long to restore [at least I have not been able to restore such connection efficiently enough.] Also, as the UPD is not a connected mode protocol, several clients application can send orders to the server modules.

### Implementation 
The code embeddded is the ESP32 modules is quite simple. The HMI is a bit more complicated as the HMI is dynamically created according to the content of an XML file which described the servers modules.
The XML used is very simple, at present there are only two kinds of control point: locomotive and track-switches. Each control point matches a ESP32 module.

### Specifics

The HMI Python software and the embedded C software are sharing a '.H' file to avoid having constants data defined twice.
The ".H" file parser is very basic, it is only serving the purpose of sharing #define between the 2 software.

# Next steps

## Following the train
The principle would be based of acquiring data from RFID Tags placed on the tracks..

## Building a Network
(not started b
***

***
