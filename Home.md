Welcome to the dw1000_rpi wiki!

# Setting up DW nodes for collecting ranging and CIR data

## Hardware:

Each node has a DWM1000 cape+Rpi. The DWM1000 cape has the DWM1000 connected with Rpi on SPI1. DWM1000 is from Decawave and includes DW1000 IC + RF front end (both inside shield) + antenna. 

### Setup on the Rpi:
* Write image
* * Get image from: https://www.raspberrypi.org/downloads/raspbian/ Raspbian Stretch Lite
* * Etcher: to write image
* Configuring SSH
* * Make a blank file with name “ssh” and save in boot repo 
* Configuring SPI
* * Set to be active (by editing config.txt in boot as below or by sudo raspi-config)
* * * # Uncomment some or all of these to enable the optional hardware interfaces
* * * dtparam=spi=on
* * * dtoverlay=enc28j60 
* * * dtoverlay=spi1-2cs 
* * * Note: spi 1 since spi1 is connected to the UWB on this module
