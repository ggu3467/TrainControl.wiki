Welcome to the TrainControl wiki!

# Model Train control via Wifi / ESP32 modules

The general topic is to embed ESP32 modules in model trains (scale O or HO). These 
modules will allow the remote control of the locomotive for speed , direction and light.
The actual implemenation is performed on O scale models of the LouisRoussy brand see: [About Louis Roussy trains](http://www.train-jouet.com/lr/lr_en_0.html)

# Project Phases
## Embedded software and HMI aka Proof of Concept

For the locomotive, the ESP32 is embedded inside and the embedded software is controled through WiFi and UDP messages. The messages are commands such as:
* Set power level
* Change direction (forward / Backward)
* Control light
And obviously the set of commands can easily be extended

### Implementation




## Following the train
The principle would be based of acquiring data from RFID Tags placed on the tracks..

## Building a Network
(not started b