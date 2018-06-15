Welcome to the dw1000_rpi wiki!

# Setting up DW nodes for collecting ranging and CIR data

## Hardware:

Each node has a DWM1000 cape+Rpi. The DWM1000 cape has the DWM1000 connected with Rpi on SPI1. DWM1000 is from Decawave and includes DW1000 IC + RF front end (both inside shield) + antenna. 

### Setup on the Rpi:
* Write image
  * Get image from: https://www.raspberrypi.org/downloads/raspbian/ Raspbian Stretch Lite
  * Etcher: to write image
* Configuring SSH
  * Make a blank file with name “ssh” and save in boot repo 
* Configuring SPI
  * Set to be active (by editing config.txt in boot as below or by sudo raspi-config)
   * Uncomment some or all of these to enable the optional hardware interfaces
   * dtparam=spi=on
   * dtoverlay=enc28j60 
   * dtoverlay=spi1-2cs 
   * Note: spi 1 since spi1 is connected to the UWB on this module

## Network architecture:

Setup all nodes on the same network and connect the PC to the network.
The nodes are named: apricot, blueberry, cranberry, derby, eggtart.
Make sure you can ping <nodename>.local from PC 

## Running the system:

* Login to all nodes. 
  * Ssh pi@nodename.local
  * Password: temppwd
* cd /home/pi/dw1000_rpi/src
* Set one node as initiator and all other nodes as responder
  * Responder nodes:
   * Run ./dw1000_3msg RESPONSE_TYPE ID NUM_MSGS 
  * RESPONSE_TYPE: RESP for ranging only, no data logging; RESPC for ranging with CIR logging on the responder
  * ID: Each node should have a unique ID addressed from 0, 1,.. If there are 3 responders, set ID 0, 1, 2 on them
  * NUM_MSGS: Number of messages to respond to. Set it to -1 for indefinite response since you can control the number of messages on the initiator
  * Example ./dw1000_3msg RESPC 0 -1 
