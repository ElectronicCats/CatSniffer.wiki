# FAQS

Find the Frequently Asked Questions about CatSniffer and Catnip here.

## What is the CatSniffer?

The CatSniffer is a powerful and versatile tool for IoT hacking and wireless security research. It is a portable, USB-powered device (it can run from a USB power bank for standalone tests) that can be used to sniff and analyze packets from a variety of wireless protocols, including LoRa, Bluetooth Low Energy, Zigbee, and Thread.

## How can I use CatSniffer?

CatSniffer requires two main steps: loading firmware to your board and running packet-sniffing software (Catnip).

1. Load the approcomaptible firmware to your CatSniffer board setting the board in bootloader mode and dragging and dropping the `.UF2` file.
2. Run Catnip.
3. Configure the software to specify the protocol, frequency band, and other settings.
4. Start capturing packets or spoofing.

## What are the features of the CatSniffer?

The CatSniffer has a number of features that make it ideal for IoT hacking and wireless security research, including

* Support for a wide range of wireless protocols
* Ability to sniff and analyze packets in real time
* Ability to capture and save packets for later analysis
* Powerful filtering and analysis tools
* Easy-to-use interface

## What can I do with the CatSniffer?

The CatSniffer can be used for a variety of purposes, including:

* Debugging IoT devices
* Detecting security vulnerabilities in IoT networks
* Conducting performance testing of IoT networks
* Monitoring IoT traffic for malicious activity

## What IoT protocols are supported by CatSniffer?

CatSniffer supports various IoT protocols, including Sub-GHz, LoRa/LoRaWAN, Bluetooth Low Energy (BLE), Zigbee, Thread, mioty, Wi-SUN, and Amazon Sidewalk.

## How can I restore the CC1352 firmware on CatSniffer?

If you accidentally flash the wrong firmware or your board gets stuck, you can restore the CC1352 firmware using different methods:

* **Using a J-Link:**
  * Materials needed: CatSniffer, J-Link Edu or J-Link PLUS Compact from SEGGER, ARM20-CTX cable, Tag-Connect TC20X0-CLIP.
    * Steps include installing J-Link, connecting cables, erasing the previous .hex file, and uploading the correct .hex file.

* **Using RP2040 (Raspberry Pi Pico) for CatSniffer V3.x and newer:**
  * Load the "free_dap_catsniffer.uf2" firmware onto the Raspberry Pi RP2040.
  * Install OpenOCD on your Windows computer.
  * Configure adapter speed, erase the CC1352 memory, and adjust chip address if needed.

## How can I restore CC1352 firmware with RP2040 for CatSniffer V3?

This method is available for CatSniffer V3.x and newer. It only deletes the current firmware on the board, re-enabling the bootloader for firmware loading using the Python tool. Steps include preparing the RP2040, loading the firmware, and using OPENOCD to erase the memory.

## What does this button do?

<p align="center">
 <img src="https://github.com/ElectronicCats/CatSniffer/assets/139595394/3306c400-22ab-4c4b-b6fd-c26df9aac00a">
 <br><i>CatSniffer v3 Board Anatomy</i></br>
</p>
