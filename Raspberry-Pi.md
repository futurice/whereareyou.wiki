# Install Slave on Raspberry Pi

## Preparation

As the default Wifi module of the Raspberry Pi doesn't support monitor mode, we recommend to buy an extra USB dongle. The Ralink 5370 Wifi Dongle (~9$ on Amazon) works fine for us.  
Please refer to [this](https://www.modmypi.com/blog/how-to-set-up-the-ralink-rt5370-wifi-dongle-on-raspian) manual to use the dongle instead of the on-board Wifi module.  

## Setup

- Connect to your Wifi network (Refer to [this](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) manual to do that from the CLI)
- Clone the repository  
- We recommend to install pandas using the apt-get package: `sudo apt-get install python-pandas`