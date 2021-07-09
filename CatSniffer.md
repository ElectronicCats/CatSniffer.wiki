# What is CatSniffer?
CatSniffer is an original multiprotocol board made for IoT (Internet of Things). It has a design type "usb stick" that allows the easy transport and use it anytime anywhere. It integrates a CC1352 chip from TI, SX1276 and SAMD21E18 all of new generation.

This board is an auditing tool for wireless network devices, that allows the user detect high bandwidht consumptions and then take early actions against malicious agents.

CatSniffer integrates a switch that allow the user work between 3 types of frecuency:
* LoRa
* Sub 1 GHz
* 2.4 GHz

## Protocols
* Thread,Zigbee
* Bluetooth 5 Low Energy (BLE)
* IEEE 802.15.4g
* 6LoWPAN (IPv6 over Low power Wireless Personal Area Networks)
* Sub 1Ghz and patented systems
* LoRa y LoRaWAN

## Features
* CatSniffer cummunicates to PC between USB-UART bridge of SAMD21E18, it's not neccessary manual driver installation (exceptions could exist).
* Compatible OS: Windows, Linux and MAC
* Autoprogram through the bootloader from TI CC. As long as it's not disable in the code. No need external programer. It can be debugged with cJTAG through the default pin.
* Antenna SMA port, for an Antenna of your choice
* LEDs of general purpose
* Reset button for SAMD21 & CC1352, Boot of CC1352 and one more for general purpose.

## Compatible Software
* Oficial TI PACKET-SNIFFER-2 v1.8
* Flash Programer 2 y Uniflash de TI
* Zigbee2mqtt
* Z-Stack-firmware

## Pre-requisites for build firmware
* CCS version: The packet sniffer firmware has been tested with CCS 10.2.
* SimpleLink CC13x2 and CC26x2 SDK 4.40.04.04
* Python 3






