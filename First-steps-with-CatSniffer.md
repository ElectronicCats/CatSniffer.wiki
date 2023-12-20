# Versions
The CatSniffer has been evolving since its first release:

* CatSniffer v1.2
* CatSniffer v1.3
* CatSniffer v2.0
* CatSniffer v2.1
* CatSniffer v3.1

This page will cover the first steps with CatSniffer V3 and V2. Mainly focusing on V3 since it is the latest one.

# Firmware

## Firmwares V3.X

In this section you will get to know the available firmwares for CatSniffer V3 for each of the two microcontrollers. 

> [!WARNING]
> ⚠️⚠️Before you load any firmware check on your CatSniffer which CC1352 model you have (CC1352P or CC1352R for Catsniffer v1.x and v2.x and CC1352P7 for Catsniffer v3.x) and use the correct firmware .hex file for your chip. IF YOU FLASH THE INCORRECT FIRMWARE TO YOUR BOARD IT MAY GET STUCK AND IT WILL NOT ALLOW YOU TO RE-PROGRAM BY BOOTLOADER. Only v3.x can be erased internally using the RP2040 as a cJTAG programmer. For versions 1 and 2 you will need an external programmer to recover the board.⚠️⚠️

### RP2040

 #### 1.  [SerialPassthroughwithboot](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/RP2040/SerialPassthroughwithboot)
 
This firmware is the most basic one for the RP2040 on the CatSniffer. It has two main functions, a direct pass through of the serial communication and setting the board in bootloader mode. The firmware uses a flag to determine what is being performed on the board. The sketch works as is, and does not require any modifications.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/VV-E1KbwL9bbxrVW08U7tmpVnkMB4qxmI4YJcJWXuhZnIt-3Sqlq6MiXrCB9IcfBEiJWel7OcgJd-0MMbWvrZ1sDlOxysEhZ0eTMGNcPyUbdJULOagPohrnWkbDUCmsxohda6mHWv63Ffi4opLriLF0" width=70%>
</p>

It uses a very simple structure to send everything read on one serial to the other. 

<p align="center">
<img src="https://lh7-us.googleusercontent.com/R41S7ky7j0Ey3LhBQryizgjbAYydHSZZi6Z12-MrtpGCUqq16SJMpBgjrEX0XYdJL87CxLeGjqIxGr5gzWVJYEUBQeVWU2rYabay6EZeI9TQwVF7FUx9KFlCWLZ2wBeJZqt4H3zir1NKQnkdF2YyEqs" width=70%>
</p>


The sketch looks for a combination of button presses to enter into bootloader mode.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/hfXIJAEUK1kaMOl25ck_dgkdqj8spi8UaLCiIDydPZ8yEdlQyItpcAFcIqUTS7kp16NxbRNwfzpdIZoeAPD3hePVIeIuudlA2nOkF2kyabTZaKATaK046kQqpkSbkQN_0CLkdSp1zRd7EtmGLAeCu68" width=50%>
</p>


#### 1.  [catSniffer_LoRa](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/RP2040/catSniffer_LoRa)

Most basic LoRa use case with the board. You can transmit C-string or Arduino string up to 256 characters long.

### CC1352P7

#### [Sniffle_CC1352P_7](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/CC1352P7/Sniffle_CC1352P_7)

Based on the [Sniffle](https://github.com/nccgroup/Sniffle) project, all credit to them.

Sniffle is a sniffer for Bluetooth 5 and 4.x (LE) using TI CC1352/CC26x2 hardware.

Sniffle has a number of useful features, including:

-   Support for BT5/4.2 extended length advertisement and data packets
    
-   Support for BT5 Channel Selection Algorithms #1 and #2
    
-   Support for all BT5 PHY modes (regular 1M, 2M, and coded modes)
    
-   Support for sniffing only advertisements and ignoring connections
    
-   Support for channel map, connection parameter, and PHY change operations
    
-   Support for advertisement filtering by MAC address and RSSI

-   Support for BT5 extended advertising (non-periodic)
    
-   Support for capturing advertisements from a target MAC on all three primary advertising channels using a single sniffer. This makes connection detection nearly 3x more reliable than most other sniffers that only sniff one advertising channel.
    
-   Easy to extend host-side software written in Python
    
-   PCAP export compatible with the Ubertooth
    
-   Wireshark compatible plugin

#### [airtag_scanner_CC1352P_7](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/CC1352P7/airtag_scanner_CC1352P_7/Release)

This firmware lets us detect nearby AirTags using the CatSniffer. After loading the firmware, if there is an AirTag near us, we can use a serial monitor to print out the information.

#### [airtag_spoofer_CC1352P_7](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/CC1352P7/airtag_spoofer_CC1352P_7/Release)

This firmware allows the board to emulate an AirTag. If there is a compatible device close to it, it will detect the board as an AirTag.

####  [sniffer_fw_cc1252P_7](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/CC1352P7/sniffer_fw_cc1252P_7) 

Firmware to be used in conjunction with Texas Instruments’ SmartRF Packet Sniffer 2 and Wireshark to sniff different IoT protocols and analyze the packages.

## Firmwares V1.X & V2.X

> [!WARNING]
> ⚠️⚠️Before you load any firmware check on your CatSniffer which CC1352 model you have (CC1352P o CC1352R for Catsniffer v1.x and v2.x and CC1352P7 for Catsniffer v3.x) and use the correct firmware .hex file for your chip. IF YOU FLASH THE INCORRECT FIRMWARE TO YOUR BOARD IT MAY GET STUCK AND IT WILL NOT ALLOW YOU TO RE-PROGRAM BY BOOTLOADER. Only v3.x can be erased internally using the RP2040 as a JTAG programmer. For versions 1 and 2 you will need an external programmer to recover the board.⚠️⚠️

### SAMD21E17

####  [LoRaCatSniffer](http://loracatsniffer)

With this sketch you can scan the LoRa spectrum. Changing the Frequency, Spreading Factor, BandWidth or the IQ signals of the radio.

#### [SX126x_PingPong_CatSniffer](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/SAMD21E17/SX126x_PingPong_CatSniffer)

This is used to test LoRa capabilities. Does a basic transmission between two LoRa devices. The sketch changes the board between sending and receiving data.

####  [SerialPassthroughwithboot](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/SAMD21E17/SerialPassthroughwithboot)
 
This firmware is the most basic one for the SAMD21on the CatSniffer. It has two main functions, a direct pass through of the serial communication and setting the board in bootloader mode. The firmware uses a flag to determine what is being performed on the board.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/Z4E7x8XvbBCAqnDe8fMi1XhgZEHokliosPrTYnAUvHnuoF-3PH9mLiESh8TcvQpAQA9RbCw9zQUrmpCXqq4wPp_7kDJgowruT9cLLc1NWSV1X_wtpIK1SjeJAHdlfa8BG4eGlQoSF-XFJ510myJN3BY" width=70%>
</p>

It uses a very simple structure to send everything read on one serial to the other.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/5X9e2-5BnLwauiYamN-ak8UrSAAbXFoooB5fUCAGaTpcN61kV0AgW7-mW9Ql-n5U-Q-RkEwyMiWZWqQ5fpVk8-nVZuzlEAFDJGYGz77mJTQTOqC5HV1C6tkfkrcRc3ozG9jvhKmeo1lUvu5gMZsWNhE" width=70%>
</p>

The sketch looks for a combination of button presses to enter into bootloader mode.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/7f4uXT8Y5M1aqBPoSRlGFthRtrYaxyWXLlSN41hxNWdvYM19a0mc_fTTuQiAdx9_oKHaqqBBzz0OKVGP3eDgCpr4ueTxoSAYAMZKOg50Y8UW8bCkxNUPz4niBqvsge1KG8jFOzk90CLu5ChKIZ_iaiE" width=50%>
</p>

#### [catSniffer_LoRa](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/SAMD21E17/catSniffer_LoRa)

Most basic LoRa use case with the board. You can transmit C-string or Arduino string up to 256 characters long

### CC1352P2 

> [!IMPORTANT]
> **It is really important to correctly identify the type of CC1352 chip that your board has**. 
**Loading the incorrect firmware to your board may get it stuck, and it will not allow you to reprogram it by bootloader**. Identifying which type of board you have is really simple, just hold your board up to a well lit space and read the inscription on the chip marked in the photos below. If you are not able to read the chip you can shine a flashlight or camera flash onto the board to be able to read it better. We also recommend using a magnifying glass or taking a close up picture with the camera flash on of the chip. If your board is a v3.x the chip should be a CC1352P7. The real issue is with v1.x and v2.x boards. This version can have either a CC1352P1 or a CC1352R1. If you flash either chip with the incorrect firmware you risk bricking your board, and it will only be possible to recover using an external cJTAG programmer.

#### [TI_PACKET_SNIFFER](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/CC1352P2/TI_PACKET_SNIFFER)

Firmware to be used in conjunction with Texas Instruments’ SmartRF Packet Sniffer 2 and Wireshark to sniff different IoT protocols and analyze the packages.

#### [airtag_scanner_CC1352P_2](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/CC1352P2/airtag_scanner_CC1352P_2/Release)
 
This firmware lets us detect nearby AirTags using the CatSniffer. After loading the firmware, if there is an AirTag near us, we can use a serial monitor to print out the information.

#### [airtag_spoofer_CC1352P_2_LAUNCHXL_tirtos7_ticlang](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/CC1352P2/airtag_spoofer_CC1352P_2_LAUNCHXL_tirtos7_ticlang/Release)

This firmware allows the board to emulate an AirTag. If there is a compatible device close to it, it will detect the board as an AirTag.

####  [ot-cc13x2-cc26x2](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V1.x_V2.x/CC1352P2/ot-cc13x2-cc26x2)

The example platform drivers are intended to present the minimal code necessary to support OpenThread. OpenThread is an open source version of the Thread protocol released by Google.

## Creating your own firmware: Creating your own .hex files

In this section, the user will learn how to create their own .hex files.

There are some prerequisites to make your .hex files compatible with CatSniffer:

 - Download and install [Code Composer Studio 12.2.0.00009](https://www.ti.com/tool/download/CCSTUDIO/12.2.0)
- Download and install [SimpleLink CC13X2 and CC26x2 SDK 3.40.00.02.](https://www.ti.com/tool/download/SIMPLELINK-CC13X2-26X2-SDK/3.40.00.02)

When the installation of both software were finished, follow the next steps to build hex file:

 1. Create a new folder inside `firmware_TI_PACKET_SNIFFER` folder or anywhere you like. Here is an example, this new folder will be our workspace. 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/ElectronicCats/CatSniffer/assets/foto69.jpg" width=80%>
</p>

 2. Open CCS and choose this new folder for the workspace.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto70.jpg" width=80%>
</p>

3. When CCS runs, go to `Window > Preferences`.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto71.jpg" width=80%>
</p>

4. Now go to `Code Composer Studio > Products`.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto72.jpg" width=80%>
</p>

5. Select in Discovered products the SimpleLink CC13x2 26x2 SDK and press install. Choose the path where the SDK was installed and click on Apply and Close.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto73.jpg" width=80%>
</p>

6. Now select the option Import Project, in the window choose the option Select search-directory and browse the next path: `C:\path\CatSniffer\firmware_TI_PACKET_SNIFFER\sniffer_fw\ide\cc1352p1lp\ccs`. Select the option `sniffer_fw` and click on finish.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto74.jpg" width=80%>
</p>

7. When the project finishes importing, do a right click on the project `sniffer_fw` and go down to properties.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto75.jpg" width=80%>
</p>

8. In the Properties window go to Arm Hex Utility and mark the option Enable Arm Hex Utility, click on Apply and Close.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto76.jpg" width=80%>
</p>

9. Now go to `ccfg.c` file and change the next values to enable the bootloader mode on CC1352:

 - `SET_CCFG_BL_CONFIG_BOOTLOADER_ENABLE...............0xC5`
 - `SET_CCFG_BL_CONFIG_BL_LEVEL.........................0x0`
 - `SET_CCFG_BL_CONFIG_BL_PIN_NUMBER...................0x0F`
 - `SET_CCFG_BL_CONFIG_BL_ENABLE.......................0xC5`

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto77.jpg" width=80%>
</p>

10. As a way to verify the hex file, it’s recommended to activate the blink of a LED. Catsniffer's CC1352 has a LED at DIO 24, changing DIO 6 to 24 to activate LED 4. When the uploading of the hex file finishes, this LED will start blinking.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto80.jpg" width=80%>
</p>

11. To build the project, do a right click on the sniffer_fw and then Build Project. and wait till it finishes.  

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto78.jpg" width=80%>
</p>

12. The hex file will appear on the path: `C:\path\CatSniffer\firmware_TI_PACKET_SNIFFER\Build Example\sniffer_fw\Debug`

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto79.jpg" width=80%>
</p>

Now you are ready to create your own hex files and upload them to CatSniffer.

# Upload Firmware

> [!WARNING]
> ⚠️⚠️Before you load any firmware check on your CatSniffer which CC1352 model you have (CC1352P or CC1352R for Catsniffer v1.x and v2.x and CC1352P7 for Catsniffer v3.x) and use the correct firmware .hex file for your chip. IF YOU FLASH THE INCORRECT FIRMWARE TO YOUR BOARD IT MAY GET STUCK AND IT WILL NOT ALLOW YOU TO RE-PROGRAM BY BOOTLOADER. Only v3.x can be erased internally using the RP2040 as a JTAG programmer. For versions 1 and 2 you will need an external programmer to recover the board. ⚠️⚠️

## RP2040 & SAMD21

### .UF2 Recommended for RP2040

> [!NOTE]
> This is the method we recommend using for loading firmware to the RP2040, the .UF2 files for RP2040 can be found on the repository. For the SAMD21 you can create an .UF2 file out of any of the available .ino programs, but we recommend just using the Arduino IDE.

1.  Connect the board to the computer
    
2.  Locate the desired firmware in the repository and save it locally. (make sure it is the correct version for your board)
    
3.  Open the file location on the file explorer
    
4.  Double tap the Reset0 button on the board to put the RP2040 in bootloader mode
    
5.  A file explorer window will open for your board
    
6.  Drag and drop the .UF2 file into the file explorer window for the board
    
7.  If the correct version was copied, the window should close automatically, if not close it manually and check for the correct firmware
    
8.  Reset your board

<p align="center">
<img src="https://lh7-us.googleusercontent.com/vl5BTYED2wuHSpAlc3fjceTf5zMyNAixoI7DTUJsmn3jj8uQ10DKi-kTaX93XvzPqeZhyQW1M2P9DU4mGCTelT2qvxy_Iz5yjWp_RBllrYE5gZL3uChxsVdIdWGrjShl5MUi-avR85XJz_9LnWSahXs" width=80%>
</p>

### [Arduino IDE](https://www.arduino.cc/en/software) &  SAMD21

> [!IMPORTANT]
> This is the method we recommend using for loading firmware to the SAMD21, the .ino files can be found on the repository and can be uploaded using the Arduino IDE using Electronic Cats SAMD Arduino Core. Using the Arduino IDE with the RP2040 is possible directly via USB with the Arduino Mbed RP2040 Core, it is important to acknowledge [one bug inside the Arduino Core for the RP2040](https://github.com/arduino/ArduinoCore-mbed/issues/532), and it's mandatory to change one line of code inside the core.
> **Firmware can also be uploaded to the SAM21 using a .UF2 file, the files will also be available on the repository.**

The Arduino Integrated Development Environment – or Arduino Software (IDE) – contains a text editor for writing code, a message area, a text console, a toolbar with buttons for standard functions, and a series of menus. It connects to different boards to upload programs and communicate with them.

You need to download and install Arduino IDE; you can find it [here](https://www.arduino.cc/en/software).

After installing Arduino IDE, open it, and you will see the following window.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/NzDJnLYxDqtGmXgw71ML-6VgkPj3etJy6wPvoeI-f4ZIH9UabyIZBGcroOmmKWxKWS5Qjqu_goz9XjzflwIKUM1s9U3pWSiHflF77_t3MJ__sKJekJqxgB0B89hVa5O2--PTSaccMCboiSNHihjPP2o" width=80%>
</p>

The next step to use our boards is to install the board’s core in the Arduino IDE. Here is a quick guide on how to install them:
#### Installing the Arduino SAMD core:

You must install the latest Arduino SAMD core. 
1. In the menu bar, select `Tools > Boards > Board Manager`.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/Lad--I2Dg9bdnkmvRRzC_q_izedfUEFACBPcikAPUPPpehrjd1t_nIr3vGbcdksh4MCwzC9nLCAtSCDvjTiYZVA2aQHbJZY2-pbdJ4nQEcXCkB8WCsGLBjFojU6QS58YoDJ_2WcwKQ3lqW0mPsPDyN4" width=80%>
</p>

2. A side window will open and in the search bar, write SAMD, a list of cores will appear, click on the install button for **Arduino SAMD Boards (32-bits ARM Cortex-Mo+)**.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/bA4yBIyEIzI8Cm-DYGdQ5Z3gM79l40DvK3-4WxVip7CB5UCxGMcFNZHJJKpOKgaorKHeHXmahFbXwxsP-AIsg7GfAGmKt9rLeX6ID88KYg75r9JrWEydBtAVRtp5Lg2xyZj3bBfX50THuAcNeTPBM0U" width=80%>
</p>

3. Installing the Electronic Cats SAMD Arduino Core:
[https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json](https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json)

Arduino allows us to add custom cores or support for non-Arduino boards using the board manager. To do this we need to add a URL on the board manager configuration. Go to `File>Preferences>Additional boards manager URLs`.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/MMuVQl9c1fcF5ZF5Gr4NFHjzHNZqgbuXCggCVTO7mswNXXJADx9fP93JClp-RY7h3hxaqt0s8a-fsA7reJHont2LrTE7cbvLfddoJ1eB4e_P3PryCTnkL_uW6U72n-eBW6HFxmfycMEXzmy3n_d9Syk" height=80%>
</p>

<p align="center">
<img src="https://lh7-us.googleusercontent.com/3MdmuzceIVQxG15L5ajnR8sgLX-VSlora1qGkXZlaJgOwLzqrV1Y3jlD7c9cVCx3_sbse3QC6KxBzqLD7Z0AvCRLyPC0VaHsUXTG6Tgvgrvjk-eJmkSYsIwmTV3SE4s0H7xuSQbzRB_lxbLWCtECWus" width=80%>
</p>  

- If you already have a URL in the space there, you can click the button to the left, jump to another line and paste the Electronic Cats URL there. [https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json](https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json)

<p align="center">
<img src="https://lh7-us.googleusercontent.com/SUCowwyuhs1SMHng0cnTQ9zC-zy6g1oCqSrdBgMYeXcemhTLcDNAXgyhuM1Sgwa-jU1uGvzVsTqUjPE_PWyoaS9L_VysA446JpcNeA-EqT8PqQmPZ4wTDstmJmG8uLecQ1QHC5Ci1pMbABUGqRG-La0" width=80%>
</p>  

- Press the "**OK**" button.
- Open the "**Boards Manager**" that is in `Tools > Board > Board Manager`.
- Now write ***Electronic Cats*** in the search bar.
- Click on install, wait for the installation to finish, and close the window.

4. In `Tools > Boards`, scroll down in the board list until you see the Electronic Cats SAMD boards.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/IDJV36kLeOcAtywNmUn6yNz1e-1pE4V-E4rMWqCCwVmEmr7FgaqZPoxAHynwtNZpSGKKcFC-gmBfCnUZ-L6287vtt2S6jCYKhhEn7IOHpAtu8eAa8aY1g8LWgsliS0ykKqdZ9s047zeVi5-nC3EbO_A" width=80%>
</p>

After downloading the core, you can upload the `.ino` files from the repository like you would do for any other board using the Arduino IDE.

## CC1352P7/P1/R1

> [!IMPORTANT]
> It is really important to correctly identify the type of CC1352 chip that your board has. Loading the incorrect firmware to your board may get it stuck and it will not allow you to reprogram it by bootloader. Identifying which type of board you have is really simple, just hold your board up on a well lit space and read the inscription on the chip marked in the photos below. If you are not able to read the chip you can shine a flashlight or camera flash onto the board to be able to read it better. We also recommend using a magnifying glass or taking a close up picture with the camera flash on of the chip. If your board is a v3.x the chip should be a CC1352P7.The real issue is with v1.x and v2.x boards. This version can have either a CC1352P1 or a CC1352R1. If you flash either chip with the incorrect firmware you risk bricking your board and it will only be possible to recover using an external cJTAG programmer.

### [Python tool (cc2538-bsl.py)](https://github.com/ElectronicCats/CatSniffer/tree/master/tools/cc2538-bsl)

 Using the Python tool is the easiest and most recommended way to flash firmware to the CC1352, since it works on any operating system. But before we start there are some preparations we need to do in order to use the python tool.

1. Download the python tool from our repository or clone the whole repository (recommended) to your computer.

2. Upload the SerialPassThroughWithBoot firmware to your board's main chip.

3. Download Python using the following [link](https://www.python.org/downloads/). Look for the Operating System of your preference, in this case we use Windows.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/R-oqjiVNx1th8sQAx6jW0zomWEr7gzFywAcSrobPaUBGe1O4hF5B_boesMiidQMP3RjbUXK0bcWbuLLpRI02pXGhFEHsFfGHBEWfMBJWQnyglw3e8v42FX7aT7vDiG-cByJqyPAUXMy2mHJehWQUTxU" width=80%>
</p>  

4. After the download is complete, install the software.
5. We recommend that you select the ‘Add to PATH’ option when installing it so you do not have to do it manually later.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/Kpd6V3frbs6TnplS0a9zCmu0YxUZkJRR5J6h-dXa75n-8-CbDADPmCYTGC4m90Hqkhgvy9guU7IN1wgTCPL_BQG5RnCQP4CsuyGmPDil8NsRBZ2AiUDI9YIit8lFz3UoCWeHPg2XpOeS5-4Z8oJrQo0" width=80%>
</p>  

6. Some python plugins are required, we can install them using the command line.
-  On the search bar, type CMD, and run it as administrator.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/FDoXAdi2mFxsaR1M_RzIknGwElU0ozsPjb9Iy2oDzfTkn9FSbGy1a5_8yUwJRgg2lSC3Vr-FoOP1Pz7PqlUMBDALcayppbniNPhk42u6Nz1NBSV-Y7yZeg-bWsn9HVdsBc1CiFoBRIkdsq6ZLqeb-QI" width=80%>
</p>  

- Execute the following commands to install the plugins.

	-   `pip install pyserial`
    
	-   `pip install intelhex`
    
	-   `pip install python-magic`
    
<p align="center">
<img src="https://lh7-us.googleusercontent.com/iXGUyP6tTsZ2FI1CqHB0MvxZUGPvHuPBKBsc9HQ1FpLrM_j9Jkj17oguPkgd78QsSXxjfOpiS654Vg3p_9KxE-y0TdQcbWimT_XQION7QvSmT6Mf2Im8aFwGvBRbhLu9YfbjNvYvOxm7FwoDh6LYUT4" width=80%>
</p>  

7. When the installation is finished, open a new cmd window or clean the console with the cls command. Then go to the path where you saved the python tool [(cc2538-bsl.py](https://github.com/ElectronicCats/CatSniffer/tree/master/tools/cc2538-bsl)) found on our repository using the cd command: `cd <directory_route>`

8. Open the folder where you saved the python tool and copy the desired firmware (the one you are going to load to the board) onto the same folder where you have the python tool.
9.  Now run the command: `python cc2538-bsl.py -h`
10. The following menu will come up

<p align="center">
<img src="https://lh7-us.googleusercontent.com/xYqW5AtmcA40b2jmBhacw1Ts-4DWQJzb5AkiWULE3Uqsx59g1V_qLRxJmQWgTlomrDs9RRCBvNZvHEf_RmdLhQDXI_3mai3OG2KH_eKUTFgqPob1W0xZLD811GFS5tz1e8QlYKZSL9F1Wb0jSR7XE1c" width=80%>
</p>  

11.  To continue with the process you need to know which COM port number has been assigned to your CatSniffer. Go to Device Manager and look for your CatSniffer device. For this example COM90 is what we are looking for.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/Of5fO4IUl2fUCr1vHiuqgrEEUeFw-2ALSMlTyQnnFJ4uKZWR109VhbHh7nBjj0-kCtoWJsAtp_O-WdJ3jkRJDkCGhs_gZEcWiKrHElD1G_CEFpyw22yse_Rxw-hLQhK1ZqUPeE7aPQq8GWpGFaMHZRo" width=80%>
</p>  

12.  Return to the cmd console and run the comman`d python cc2538-bsl.py -p COMXX`. The argument -p is used to open the port, if the port is opened, then the connection was successful.

 <p align="center">
<img src="https://lh7-us.googleusercontent.com/PRAsZJv9wUw_JXy4zN192PZo4oFKILsfIIFipVdUHCwc0OWumahQmNA4eAqnGvDjuMRHCbFe3_MYbceoiJtxKqwKFEdY6KBaCpxjL7RQ-qo4rO5RbRyE4okfkpVVW57aF5dl1kll0muTtFMsXi7T0wM" width=80%>
</p>  

13. Put your CatSniffer in bootloader mode and then write in console python cc2538-bsl.py -e -w -v -p COM39 sniffer_fw_CC1352R.hex. The argument -e erase the memory, the -w write on the chip and -v verify the image, the last parameter is the name of the file with extension. The .hex file must be on the folder cc2538-bsl.

 <p align="center">
<img src="https://lh7-us.googleusercontent.com/nex-bQaoG_FLxlJQWv0pviy8Kvrd44ynpiI1RpEdVU-WRl59l1MVWtcb7R77kf5gWL_4lgzxrlaxsl_GVrTisz0sMrQXjw_6djMoIcRyCFB3jvlpFIoNrJom74alJW0eX_lLo3LmYwe3YSihgOoKAwI" width=80%>
</p>  

 <p align="center">
<img src="https://lh7-us.googleusercontent.com/yG0wZQH-CMB3kZPKJhAqRCELwm2_iUQBwuw8dC-RIl1b5BU3O4JkcSP9bHzTM-WpylG-LSwUER5Y9PqA2n1PIHSaucccXgRgEQ2K8sG6N8dk8uBOimwhRYjYJET9sRyS0ju-OFwXAr2D_Pgt7PNBcIM" width=80%>
</p> 

14. Once the procedure finishes, LED 4 will start blinking indicating that CatSniffer has been successfully flashed.

This was the procedure to flash the CC1352 with python, enjoy now!

https://github.com/ElectronicCats/CatSniffer/assets/139595394/713ab0c0-a383-4dd9-b744-e5ec867ad0a6

For common issues with this method, please check our [FAQ section](https://github.com/ElectronicCats/CatSniffer/wiki/FAQ).

## Recover your board
If you have encountered an issue with your board that is not letting you load any firmware to the cc1352 in your board, please check out the section on how to recover your board.

## Smart RF Packet Sniffer 2

[SmartRF Packet Sniffer](https://www.ti.com/tool/PACKET-SNIFFER) is a PC software application that can display and store radio packets captured by a listening RF device. The capture device is connected to the PC via USB. Various RF protocols are supported. The Packet Sniffer filters and decodes packets and displays them in a convenient way, such as Wireshark for the CC13xx and CC26xx devices.

**Version**:

 - For CatSniffer v3.X you can use the latest version, 1.10 at the moment.
 - For CatSniffer v1.X and v2.X you will need to use version 1.8.0. To download earlier versions of the software you need a Texas Instruments account.

### Download  & installation

If you are going to use SmartRF Packet Sniffer alongside Wireshark, we recommend you install that first. This way the Packet Sniffer installer will recognize Wireshark on your system and configure it.

To download this software you will need to log in to a Texas Instruments account or create a new one if you do not have one.
  
1. Go to the download link for the software: [PACKET SNIFFER](https://www.ti.com/tool/PACKET-SNIFFER#downloads)

 <p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto10.jpg" width=80%>
</p> 

2. Go to the calculation tool section and click on the ‘***Download option***’ button.

 <p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto11.jpg" width=80%>
</p> 

3. A menu will open and display a download link for the latest version.

4. If you need an earlier version you will need to click on the ‘View all versions’ link. And select the correct one for you.

5. The program will be downloaded on a `.zip` file, go to the route where it was downloaded and extract the files.

 <p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto18.jpg" width=80%>
</p> 

6. After the files have been extracted, execute the `Setup_SmartRF_Packet_Sniffer2_1.x.x.exe` file as administrator.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto19.jpg" width=80%>
</p> 

8. During the installation if ***Wireshark*** was installed correctly first, the installer will prompt you with an option to copy the dissector plugins to the Wireshark installation. Accept this and continue with the installation.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto20.jpg" width=80%>
</p> 

### Using [SmartRF Packet Sniffer](https://www.ti.com/tool/PACKET-SNIFFER) 2

To use this software with your CatSniffer first you will need to load the `SerialPassthroughwithboot.ino` and the sniffer firmware (this one is different for every cc1352 chip) to your board. Depending on which version of the board you have the process will change slightly. You can check the Loading Firmware section of this Wiki if you need any help.
**If you have loaded both firmwares to your board you can continue.**

1. Plug your CatSniffer to your PC using the provided USB-C cable.

2. Run **SmartRF Packet Sniffer 2**. The software will begin to search for compatible devices.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto22.jpg" width=80%>
</p> 

3. When the search finishes if a compatible device was detected, the option ‘**Device Configuration**’ will be enabled, click there and a new window will open.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto23.jpg" width=80%>
</p> 

4. In the device configuration window you will see the information for the connected device. Check the box for using the board. Now you can click on the ‘**Configure**’ button.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto24.jpg" width=80%>
</p> 

5. A new window called ‘**Radio Options**’ will open. In this window you can select the protocol and frequency band you want to sniff. Click okay when you have configured it to your preferences.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto25.jpg" width=80%>
</p> 

6. You will be taken back to the ‘**Device configuration**’ window. You can now click on the ‘**Start**’ button to start sniffing.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto30.jpg" width=80%>
</p> 

7. You will be taken to the original window, and you will see the status section change to Running and Connecting. You will also see the number of incoming and outgoing packages.

<p align="center">
<img src="https://github.com/ElectronicCats/CatSniffer/wiki/assets/foto31.jpg" width=80%>
</p> 

8. If you are going to use Wireshark with SmartRF Packet Sniffer, you will need to go to `Options > Data Output` and then check that the option for ‘**Use Pipe**’ is selected.

## Wireshark

Wireshark is a network packet analyzer. A network packet analyzer presents captured packet data in as much detail as possible.

### Download and Install

1. Go to the Wireshark webpage and to the ‘**Get Started**’ section: [Wireshark](https://www.wireshark.org/)
2. Download and run the latest version.
3. Preferably select the default installation path.
4. Install ALL the additional components requested.5
5. We recommend using the latest stable version of Npcap. Optionally, you can use the Npcap version shipped with the installer.
6. Follow the last stamps on the installer and you are done with this section.

### Using Wireshark with SmartRF Packet Sniffer 2

1. First we will need to verify that the **Texas Instruments SmartRF Packet Sniffer** plugins were installed correctly on **Wireshark**. Click on the plugins tab on Wireshark and check if the following plugins were installed:

	-   ti802154ge-x(86/64)-2x.dll  
	-   tirpi-x(86/64)-2x.dll
	-   ti-ble-packet-info-x(86/64)-2x.dll
    
2. Press the Windows key, type Wireshark, right-click on the Wireshark icon and then click on ‘***Open file location***’

3. Locate the `Wireshark.exe` file, right click on it and then click on ‘Create a shortcut’.

4. A shortcut will be created on your desktop. Right-click on the shortcut and click on properties. Go to the shortcut tab and on the ‘**Target**’ space modify the path adding -`i\\.\pipe\tiwspc_data -k`.

5. Click apply and then ok.

6. Open **Packet Sniffer** as mentioned in the previous section and then run Wireshark from your shortcut.

7. You will now see the packages being sniffed.

## [pycatsniffer tool](https://github.com/ElectronicCats/CatSniffer/tree/master/tools/pycatsniffer) (BETA)

This tool is being developed by us as an alternative to **Texas Instruments SmartRF Packet Sniffer 2** on linux. It is a Python module that uses a CatSniffer (TI CC1352 chip) to sniff packets and pipe them to (primarily) Wireshark.

> [!IMPORTANT]
> At the moment pycatsniffer only supports packet capture of the following protocols: Bluetooth Low Energy Advertising Channels (does not support decryption of encrypted packets).

This tool is a mashup of three existing GitHub projects:
-   **ccsniffpiper**: A python tool by Andrew Dodd, based on the two below, that pipes the captured frames to wireshark.
-   **sensniff**: A python tool by George Oikonomou to capture packets with the "sensniff" firmware for the TI CC2531 sniffer.
-   **ccsniffer**: A python module by Christian Panton to capture packets with the original TI firmware and print them to stdout.

Pycatsniffer can run in interactive or headless mode. In interactive mode, the user can change the radio channel while running.

Pycatsniffer takes packets captured by the CatSniffer and pipes them in a PCAP format to a named pipe. By default, the pipe is: `/temp/ccsniffpiper`.

Default mode starts with Bluetooth Low Energy configuration. For BLE, the advertising channel (37, 38 or 39) must be selected, the default is 37.

The capture device can be configured to follow a data connection between a specific Bluetooth Low Energy Master (Initiator) and Slave device. Type `-a` in the options menu and write the address of the Initiator (Master) device next. If this option is not setted, the capture device will start to follow the first data connection that appears on the selected advertising channel.

### Using pycatsniffer.py
> [!IMPORTANT]
> Before we start you will need to have python3 and pyserial installed on your computer. If you need help with this you can refer to the ‘Loading Firmware’ section and then to the section ‘Python tool cc2538-bsl.py’.

1. Once you have the previous requirements installed, download the pycatsniffer from our repository.

2. Connect your CatSniffer board to your computer.

3. Load the `SerialPasstrhoughwithboot.ino` and the latest sniffer firmware to your board. Check the Available and Loading Firmware sections.

4. Open a terminal window and navigate to the folder where you saved the python tool.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/VAJLDEf64drL76YcOMOjmB9Evhn4QxEpyCfN1qanpBryAUKvZGvHHE_SJEPm0VZGBmvmBsIYtOyyqQCRABN9ng-PyfHec-ufJN6pxaHhcX8DOdXkK-fXdaCw4FUZcS_wWkYEPUYRV7TNEzF4gkD7Pgc" width=80%>
</p> 

5. To run the script in the default behavior, run the command: `python pycatsniffer.py`

You might need to run `python3 pycatsniffer.py`. A menu with the following commands will open on the terminal:

<p align="center">
<img src="https://lh7-us.googleusercontent.com/MvwenOBOQlC7NVJQ3Dyx0QZMrtR09QMt9SuWdgoPCvCJ6jYUPwc7UzLCTDEiTAIk7iGF5TpuQTF8OVyw032BzpujEDXiN3S2RS7XKPIkwFNVcHw20jL4OwH6p8gHGEe5rhkAmUGvp7w9OUVL4E3g6ys" width=80%>
</p> 

In this mode you will only be able to see the captured packets on the terminal.

6. You can start the packet capture by pressing the ‘`s`’ key and then ‘**Enter**’. To stop the capture press the ‘`s`’ key and then ‘**Enter**’ again.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/LIbEqGCD_6IQIw02GYNq77BDSWtd4-FxykzRYBTO750S4Ha3aulshpZvp5trqEIJk0SpOZTPs5H1Ne18pIbaNlYcdWnCUX-EDupWAp16yclH5VFgDoxnhHhLCwAYIA5k6EFA4m4cZsImktByOt0TYW8" width=80%>
</p>

7. To run in normal mode and pipe using `/tmp/ccsniffpiper` type `sudo python pycatsniffer.py -f /tmp/ccsniffpiper` in the terminal

<p align="center">
<img src="https://lh7-us.googleusercontent.com/YPtBRglApJ7X8rV9rnkGonm-arOwd625HMmsV0WFC95XS8QjITxW2makF9PgH4Vzqt1DU4w9-1Q9DH3wCawfA_I5JyA6t0Qah57fDiExveglHeP7jIG1KEpLeyIa_cg7wNX1zmXC04yHsjpNy8LWpsg" width=80%>
</p>
  
8. The process is the same to start the packet capture, press the ‘s’ key and then ‘Enter’. To stop the capture press the ‘s’ key and then ‘Enter’ again.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/4pBFgziF5Bi0vswbzL_18lZEdBqzS6bA7asa3ErRj0_Rafq6lZz52bCV3qvXkbdgi0uYopkB-j5yx6Se8rEu01WFYSIXgyh1PAOKMlrSy3YUWnK2N0Mm_OrqTPoOq66XfXkzMCtTPikJfaOjMOxBxp4" width=80%>
</p>
  
9. You will see the packages again on the terminal window showing the ‘Remote end not reading’, until you run wireshark.

10. Run wireshark using the command `sudo wireshark`.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/Mh57tNqa7TfB9zIiPMpqvqOpyPIZfsX4i9wDkeDnP3SXISx_2nTapWkSbsoIieHLv1FZKVKku73od7LwgOtfA-G0BsZjAS4dwjfexz7JXwkx8z0BePlzt3j9iEczfrt9vHVg7DhJiXV8H3XRwOphwSM" width=80%>
</p> 

11. Now go to Wireshark and go to `Capture > Options > Manage Interfaces > Pipes`  click on ***+*** to add a `new pipe > type /tmp/ccsniffpiper` and apply.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/FLYctUr6qydr6UqSbQps2FyFB_3p9lfuspusWbRLbfNgQShTUxYDZR5KYYx-RCo8pfel-ad3MZlFEW64OMcUAivzHooLv0pW77d3H6TweQBAk5oPqwqUXC5jHLFEaDQXzRopstlkGLkTmAIpikUCCW8" width=80%>
<img src="https://lh7-us.googleusercontent.com/_nhXcTWwJb2h6OCsGzDMl0pGNIcuVg9KajscuJ7eyvoEuv5v9qTNVIxX2EDcwHo5YtgzT4D1azFYfulBXIouS_zBi4XvewREigHfggOlL86llzlhvFcwAnZShCFZwPhjNa8v1GNjEnix5SIEL1C3Qvc" width=80%>
<img src="https://lh7-us.googleusercontent.com/WKD-lhv_Xkr46Et80ZM43j1_g53wx5nkaqzAN0tMOm7TNlfohtRJSxZW6V3JwFK85BozEF1Hiko1uLbIJyy9H6xHZlNsiOwlsmnBTUknQQxCI6o4e4K6Y2QMGn4zkuF0wpWIlfGdLksqRKFPAoE0du0" width=80%>
</p> 

> [!NOTE]
> The pipe will not be saved. You will need to add it again next time.

12. Click the start button to start a capture.

The pipe will then appear as an interface. You will now see the captured packets in Wireshark.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/zui2ezugeb8kCX8d28iu0z-eazypHH-sM7bsc_5G9-dc3EqEEM71NioGVGr1G5W-MgKR6wEIqrBT7haS5kyq5qRjxes0It1oYd1l1qCxtCCZGbh5Bev4Roz5Gnao9S-jA9xrbCw43oUQxfMMPyXJVKE" width=80%>
</p> 

## [Sniffle](https://github.com/nccgroup/Sniffle/tree/master)

Sniffle is a sniffer for Bluetooth 5 and 4.x (LE) using TI CC1352/CC26x2 hardware.

Sniffle has a number of useful features, including:

-   Support for BT5/4.2 extended length advertisement and data packets
    
-   Support for BT5 Channel Selection Algorithms #1 and #2
    
-   Support for all BT5 PHY modes (regular 1M, 2M, and coded modes)
    
-   Support for sniffing only advertisements and ignoring connections
    
-   Support for channel map, connection parameter, and PHY change operations
    
-   Support for advertisement filtering by MAC address and RSSI
    
-   Support for BT5 extended advertising (non-periodic)
    
-   Support for capturing advertisements from a target MAC on all three primary advertising channels using a single sniffer. This makes connection detection nearly 3x more reliable than most other sniffers that only sniff one advertising channel.
    
-   Easy to extend host-side software written in Python
    
-   PCAP export compatible with the Ubertooth
    
-   Wireshark compatible plugin

### Using Sniffle

1. Load the corresponding ‘sniffle.hex’ firmware to your board’s CC1352 chip. You can find the precompiled hex file on our [repositoy](https://github.com/ElectronicCats/CatSniffer/tree/master/firmware/V3.x/CC1352P7/Sniffle_CC1352P_7).

<p align="center">
<img src="https://lh7-us.googleusercontent.com/w8cpO_08izSlIec0zRYMnZg1eezBA3APBitBPxNYY_HywfQBdzMyB4YvicOJVxfmtNjGTBdzFNPXdZdxUC4jzzlPJg3tHjlbRc86f3rQTGQdO4l_aqI-IWLdNV8ehh2g9qHbKv7TURXH26VmdxlA7qA" width=80%>
</p>

<p align="center">
<img src="https://lh7-us.googleusercontent.com/Cnc-mJlj4qEF6IGezno8Gan3HZiXo7H98Q3V2L3Mp6sOp-YiDrII4lyVESGNVfVcV3CGsSKtQgy0Eh98YTuq2czi5v35wygcuDqz-SeHzqkZ2oFWXtiz52zxMWFo6dc5__NcULkurBMvausZTWAdCUw" width=80%>
</p>

2. Once the Sniffle firmware has been loaded to the board, it is ready to be used with the Sniffle scripts.

3. We recommend you clone the [Sniffle Repository](https://github.com/nccgroup/Sniffle) so you have all the latest versions of the tools. Alternatively you can download the .zip file from the repository.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/yVoiQ83FcndVVxgOM4Y7SCf9U99WvsHVyP9COZ-Ww0O9Eooxq8SZ-zwNo8R5-f7NbnF_ccpFoYEDgqnMVwYoEaWrMGHfe-Ujd222tr5UrqpS5gKOZSc2o1jGy4W_XyCNx3AiTUxhAbicEHf64qr2J4A" width=80%>
</p>

4. After downloading everything, go to the terminal and navigate to the location where you saved the repository files.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/LKXjSWHkkrO1bGZOKSE_Y__E2boGfAAzonZcEPYRfylm5gnmXphrKtHs2XD4AuhAr9y3xpI8t4wXTzI7FjmUMKkwzGiNTi66U5LvOhDn-y0kVko48nxmEBV2IaHSta5G_YIqAUb-8zwXDR6mU_VRFDU" width=80%>
</p>

5. Go into the ‘python_cli’ folder.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/N_lFCyewwcJuJRnG-yG0lReqEQOz0O7A3FA5YtXzHHF5O_177nWUgP36i7b_XoPR2pYVhhXAD0dqO6KQ8y_aiXlIBKkMDyz_lGaixh9MDFfUHxF6XHxvdY3LesKTIxb5PNCNt8SAOetuYTTOJ7b4YAQ" width=80%>
</p>

6. Here you can run any of the available tools.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/CtM1b-uGT1T2hKPzPPyKWAQfECQEXmEBCeOsdKn9t6zr8v4SIAtQfyUfN_xBvh3QMSrzSLoA02hL1EsYwZbxJnyfoYd-QqMybIOIXOTIG3w47JOIyWExbL7dH5QTmF0y2HTxaBDIKcrzOzjXacyvzBk" width=80%>
</p>

7. In the Sniffle Repository you can find the ‘Usage Examples’ section on their readme to get a good idea on the type of things you can do with the tools. You can see here the most basic use of the ‘`sniffer_receiver.py`’ tool. By just running the sniffer_receiver tool and specifying the COM port for our CatSniffer.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/MsJx9Kf-FKYKzIavxnuvoqbZ1sQVqyP5wpQCwz1NEoPBjUL1Q47QttXPRK9LNh9CaXs8s_8foKTYE_DmI0mf9hrzrV8sZgW4lolw7XBR-vzvhJP60FlN1ZXHSWO6CY-oiUQoBe3qS4ZenfyA8UcNIeo" width=80%>
</p>

You can refer to the Sniffle Repository to see all the different options you can configure while using the tools.

### Using Sniffle with Wireshark

Sniffle includes a Wireshark plugin that makes it possible to launch Sniffle automatically from the Wireshark GUI by selecting the 'Sniffle' capture interface.

1. To install the Sniffle plugin, first find the location of your Personal Extcap folder in the 'About Wireshark' dialog (`Help > About Wireshark > Folders > Personal Extcap path`).
	- On Unix systems, this folder is typically located at `~/.config/wireshark/extcap`.
	- Under Windows, it can be found at `%USERPROFILE%\AppData\Roaming\Wireshark\extcap`.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/AHtp6JitjcRtzRwZTHOho9Jds52IHFaIKIoh8OiF06XQMNRwU2bhviwpnp2n1Kz-FNLbFewL-vfHUGVUKsJuwl8isBPSXH67v3x4AYB47CvlqCvvoOVe9DRLomypgEuCv2UDOoo3zz7i5PZEGLnJpKU" width=80%>
</p>

 2. Copy the following files from the `python_cli` directory into your Personal Extcap folder:
 
 - `python_cli/pcap.py`
 - `python_cli/packet_decoder.py`
 - `python_cli/sniffle_hw.py`
 - `python_cli/sniffle_extcap.py`
 - `python_cli/sniffle_extcap.bat` (***Windows only***)

<p align="center">
<img src="https://lh7-us.googleusercontent.com/RUK2LGqXHr1jtjmHijRyk4jCcw8ab7TzBnYB7zDLZKoUHZBYvc_TSfZZ97xWU1u7Gu68i2nTGMH-bHzW5l18ilpkD-icGCJgtFYviooxQ489m1TmC_YwtTO9Ba8P9zKfSe0cEAX33IxGQJdhc2BkY4k" width=50%>
<img src="https://lh7-us.googleusercontent.com/uDme0XpuszPAQQixK5zAfI1s0HH06hCV3UCHAjlsnw6nLbJgP0B2V7bODqyKtT0bHTVriPS7zDSYUPHFj_sw5WyrMaT3lA5_WtW0Whnmcdnj1XRPHTZxCM7EYLmtR_hXFYGT4RA8RiRKK3Yxp7ytuJk" width=50%>
</p>

- On Unix systems, ensure that the main plugin script is marked executable:

    chmod +x ~/.config/wireshark/extcap/sniffle_extcap.py

- On Windows, it may be necessary to edit `sniffle_extcap.bat` to specify the location of the python interpreter if the installation directory is not included in the PATH, e.g.:

    @echo off
    C:\my_python_install\python.exe "%~dp0sniffle_extcap.py" %*

3. Once the plugin has been installed, restart Wireshark or choose Capture > Refresh Interfaces to enable the Sniffle interface.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/SGFJ30h6voNLv3RnBca81MvX9N6-ISI00KmCfs8OQhAD2xRmo-95dUb5iLPGZmpb-rhIuIxUd2RFE7G9wxk4y3V2NCVuHccNjeYBH2kU37h81Y_3mO8AJLWB9fr79Sb-O5v63MhDW48f6qrLZbdM6u4" width=30%>
<img src="https://lh7-us.googleusercontent.com/jOYohCZPYKGjO9fFVPyjvUgiuDgKlAJ_qNl8EkKF0o8iLFJlUmn5gzEja00Y95XxCFluVXdaKFAbVNu7kWux3usowQ8xvQCjaKI1OIzacjkXRoIY1CBnEYtjv9_uJ7Nv2YC6BnNj0X341NcS7hR7beA" width=70%>
</p>

4. Double click on the capture option for Sniffle BLE sniffer, and you will start seeing the sniffed packages.

<p align="center">
<img src="https://lh7-us.googleusercontent.com/jFXdKF1z81b9Pm_GUKPw4vDwCv8JccIuH2xUt4P1-smTNhdBOEoE--GzEsn3_hpTeHAMD0-AMoUnko52_fQ297-eyixRxl7Q0SRv9WTyZQ29A-S5ihyEA7r6ejo3V2B00YMYgRjv113anGYdPtJ_7QA" width=80%>
</p>
 
## Ubiqua Protocol Analyzer

[**Ubiqua Protocol Analyzer**](https://www.ubilogix.com/) integrates decoders for leading IEEE 802.15.4-based protocols, including Zigbee, Thread, and 6LowPAN; with a wide range of analysis features to create a powerful, user-friendly, fast, and scalable debugging tool, tailored to help engineers through the different phases of the Internet of Things application development process. This is a paid software and so requires a subscription to use.
