# What is CatSniffer

CatSniffer (😼) is an innovative, multi-protocol, multi-band circuit board for sniffing, communicating, and attacking IoT (Internet of Things) devices. It was designed as a highly portable USB stick that integrates TI CC1352, Semtech SX1262, and Microchip SAMD21E17 (V1.x and V2.x)/RP2040 (V3.x). This board is a Swiss Army knife for IoT security researchers, developers, and enthusiasts. It's highly versatile and compatible with a wide array of software.

# Technical Specifications

## v3.1
 - [CC1352P7](https://www.ti.com/lit/ds/symlink/cc1352p7.pdf?ts=1695751404524&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FCC1352P7%253Futm_source%253Dgoogle%2526utm_medium%253Dcpc%2526utm_campaign%253Depd-null-null-GPN_EN-cpc-pf-google-wwe%2526utm_content%253DCC1352P7%2526ds_k%253DCC1352P7%2526DCM%253Dyes%2526gclid%253DCjwKCAjwgsqoBhBNEiwAwe5w06X253EPyg3Rsym66zMnJBIE7DvImc5pmMNvJZkujitI_28IG7wIrBoCz1MQAvD_BwE%2526gclsrc%253Daw.ds)
   - Powerful 48-MHz Arm® Cortex®-M4F processor
   -  704KB flash program memory
   -   256KB of ROM for protocols and library functions
   -  8KB of cache SRAM
   -  144KB of ultra-low leakage SRAM with parity for high-reliability operation
   -   Dual-band Sub-1 GHz and 2.4 GHz operation
   -   Dynamic multiprotocol manager (DMM) driver
   -   Programmable radio includes support for 2-(G)FSK, 4-(G)FSK, MSK, OOK, Bluetooth® 5.2 Low Energy, IEEE 802.15.4 PHY and MAC
   -   Supports over-the-air upgrade (OTA)

- [RP 2040](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf?_gl=1*8qarpc*_ga*MjA3MjE5NzA2OC4xNjk1NzUyMDM5*_ga_22FD70LWDS*MTY5NTc1MjAzOS4xLjAuMTY5NTc1MjAzOS4wLjAuMA..)

	 -   Dual ARM Cortex-M0+ @ 133MHz
	 -   264kB on-chip SRAM in six independent banks
	-   Support for up to 16MB of off-chip Flash memory via dedicated QSPI bus
	-   DMA controller
	-   Fully-connected AHB crossbar
	-   Interpolator and integer divider peripherals
	-   On-chip programmable LDO to generate core voltage
	-   2 on-chip PLLs to generate USB and core clocks
	-   30 GPIO pins, 4 of which can be used as analogue inputs
	-   2 UARTs
	-   2 SPI controllers
	-   2 I2C controllers
	-   16 PWM channels
	-   USB 1.1 controller and PHY, with host and device support
	-   8 PIO state machines
    

- [SX1262](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R000000Un7F/yT.fKdAr9ZAo3cJLc4F2cBdUsMftpT2vsOICP7NmvMo)

	-   LoRa and FSK Modem
	-   170dB maximum link budget (SX1262 / 68)
	-   +22dBm or +15dBm high efficiency PA
	-   Low RX current of 4.6mA
	-   Integrated DC-DC converter and LDO
	-   Programmable bit rate up to 62.5kbps LoRa and 300kbps FSK
	-   High sensitivity: down to -148dBm
	-   88dB blocking immunity at 1MHz offset
	-   Co-channel rejection of 19dB in LoRa mode
	-   FSK, GFSK, MSK, GMSK, LoRa and Long Range FHSS modulations
	-   Built-in bit synchronizer for clock recovery
	-   Automatic Channel Activity Detection (CAD) with ultra-fast AFC

- Supported antennas
	- 433 MHz up to 13dBm
	- 2.4 GHz up to 10 dBm

### Main Feature v3.X
-   Compatible with Windows, Linux, and MAC.
-   CatSniffer can operate in 3 different frequencies: LoRa, Sub 1 GHz, and 2.4 GHz.
-   "The SimpleLink™ CC1352P7 device is a multiprotocol and multi-band Sub-1 GHz and 2.4-GHz wireless microcontroller (MCU).
-   CatSniffer uses RP2040 as a USB-UART bridge to communicate with the CC1352 chip.
-   Auto program through the bootloader from TI CC (as long as it's not disabled in the code). There is no need for an external programmer; it can be debugged with cJTAG through the default pin.
-   Antenna SMA port for an Antenna of your choice
-   LEDs of general-purpose
-   Reset button for RP2040 & CC1352, Boot of CC1352, and one more for general purpose.

### Supported protocols v3.X
-   Thread
-   Zigbee
-   Bluetooth 5 Low Energy (BLE)
-   IEEE 802.15.4g
-   6LoWPAN (IPv6 over Low power Wireless Personal Area Networks)
-   Sub 1Ghz and patented systems
-   LoRa/LoRaWAN
-   Wi-SUN
-   Amazon Sidewalk
-   mioty®

## v1.X & v2.X
- [CC1352P1](https://www.ti.com/lit/ds/swrs192f/swrs192f.pdf?ts=1695844247098&ref_url=https%253A%252F%252Fwww.ti.com%252Ftool%252FLAUNCHXL-CC1352P)

	-   Powerful 48-MHz Arm® Cortex®-M4F processor
	-   EEMBC CoreMark® score: 148
	-   352KB of in-system programmable flash
	-   256KB of ROM for protocols and library functions
	-   8KB of cache SRAM (alternatively available as general-purpose RAM)
	-   80KB of ultra-low leakage SRAM. The SRAM is protected by parity to ensure high reliability of operation.
	-   2-pin cJTAG and JTAG debugging
	-   Supports over-the-air (OTA) update
    
- [CC1352R1](https://www.ti.com/lit/ds/symlink/cc1352r.pdf?ts=1695844358408&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FCC1352R%253Futm_source%253Dgoogle%2526utm_medium%253Dcpc%2526utm_campaign%253Depd-null-null-gpn_en-cpc-pf-google-wwe%2526utm_content%253Dcc1352r%2526ds_k%253D%25257b_dssearchterm%25257d%2526DCM%253Dyes%2526gclid%253DCj0KCQjwpc-oBhCGARIsAH6ote_8nfZl_QQ-cLgG_ofKoAxIIzpbcu-kTo5nzjrMhbASOHd2QdRxn7UaAqEZEALw_wcB%2526gclsrc%253Daw.ds)

	-   Powerful 48-MHz Arm® Cortex®-M4F processor
	-   EEMBC CoreMark® score: 148
	-   352KB of in-system programmable flash
	-   256KB of ROM for protocols and library functions
	-   8KB of cache SRAM (alternatively available as  general-purpose RAM)
	-   80KB of ultra-low leakage SRAM. The SRAM is protected by parity to ensure high reliability of operation.
	-   2-pin cJTAG and JTAG debugging
	-   Supports over-the-air (OTA) update

- [SAMD21E17](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/DataSheets/SAM-D21-DA1-Family-Data-Sheet-DS40001882H.pdf)

	-   128KB of flash and 16KB of SRAM	    
	-   4K RWW support on MRL D version
	-   Up to 48MHz operating frequency
	-   Four serial communication modules (SERCOM) configurable as UART/USART, SPI or I2C, three 16-bit timer/counters, 32-bit Real-Time Clock and calendar, 18 PWM channels, one 14-channel 12-bit ADC, one 10-bit DAC
	-   Full Speed USB Device and embedded Host
	-   Support for up to 60 touch channels
	-   1.62V to 3.63V power supply
	    

- [SX1262](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R000000Un7F/yT.fKdAr9ZAo3cJLc4F2cBdUsMftpT2vsOICP7NmvMo)

	-   LoRa and FSK Modem
	-   170dB maximum link budget (SX1262 / 68)
	-   +22dBm or +15dBm high efficiency PA
	-   Low RX current of 4.6mA
	-   Integrated DC-DC converter and LDO
	-   Programmable bit rate up to 62.5kbps LoRa and 300kbps FSK
	-   High sensitivity: down to -148dBm
	-   88dB blocking immunity at 1MHz offset
	-   Co-channel rejection of 19dB in LoRa mode
	-   FSK, GFSK, MSK, GMSK, LoRa and Long Range FHSS modulations
	-   Built-in bit synchronizer for clock recovery
	-   Automatic Channel Activity Detection (CAD) with ultra-fast AFC

- Supported antennas v1.X & v2.X
	- 868/915 MHz up to 14 dBm
	- 2.4 GHz up to 20 dBm

### Main features v1.X & v2.X
-   Compatible with Windows, Linux, and MAC.
-   CatSniffer can operate in 3 different frequencies: LoRa, Sub 1 GHz, and 2.4 GHz.
-   "The SimpleLink™ CC1352P1F3RGZ device is a multiprotocol and multi-band Sub-1 GHz and 2.4-GHz wireless microcontroller (MCU)
-   CatSniffer uses SAMD21E17 as a USB-UART bridge to communicate with the CC1352 chip.
-   Auto program through the bootloader from TI CC (as long as it's not disabled in the code). There is no need for an external programmer; it can be debugged with cJTAG through the default pin.
-   Antenna SMA port for an Antenna of your choice
-   LEDs of general-purpose
-   Reset button for SAMD21 & CC1352, Boot of CC1352, and one more for general purpose (1.x and 2.x).

### Supported protocols v1.X & v2.X
-   Thread
-   Zigbee
-   Bluetooth 5 Low Energy (BLE)
-   IEEE 802.15.4g
-   6LoWPAN (IPv6 over Low power Wireless Personal Area Networks)
-   Sub 1Ghz and patented systems
-   LoRa/LoRaWAN

## Differences between versions
-   **v1.x/2.x** has **SAMD21E17A** as a main microcontroller, from Microchip, allowing the communication between **CC1352** and the **USB serial**, as well as the **SPI** to control the SX1262.
-   **v3.x** has an **RP2040** as a  main microcontroller, from Raspberry Pi, allowing the communication between **CC1352** and the **USB serial**, as well as the SPI to control the **SX1262**.
-   The **SAMD21E17** can be programmed directly via USB with the Electronic Cats SAMD Arduino Core.
-   The **RP2040** can be programmed directly via USB with the Arduino Mbed RP2040 Core, it is important to acknowledge one bug inside the Arduino Core for the RP2040, and it's mandatory to change one line of code inside the core.
-   The **CC1352P1** can be programmed via Serial using the **cc2538 tool** with the specific hex file you want to flash, if you flash the **CC1352P1** incorrectly, it may get stuck and it WILL NOT ALLOW YOU TO RE-PROGRAM BY BOOTLOADER, to re-flash the board you will need to erase the **CC1352P1** with any **cJTAG** programmer, to enable the serial bootloader again, you can read more about this in the wiki.
-   The **CC1352P7** can be programmed via Serial using the **cc2538 tool** with the specific hex file you want to flash, if you flash incorrectly the **CC1352P7**, it may get stuck, but in this version we included a **JTAG** connection to erase all the flash, to enable the serial bootloader again. In this version the **RP2040** is connected internally and can be used to erase the **CC1352P7** and enable bootloader again.

## Board Anatomy

![image37](https://github.com/ElectronicCats/CatSniffer/assets/139595394/04aad87a-17cd-464e-aa8c-0a2059d23647)


## Block diagrams
![Diagrama a bloques V3](https://github.com/ElectronicCats/CatSniffer/assets/139595394/9467331c-014f-48a6-9934-0a0b5fa63f27)
![Diagrama a bloques V2](https://github.com/ElectronicCats/CatSniffer/assets/139595394/e6c0238a-13c4-4fa2-b401-1d1cedf702f0)

# Schematic v3.1

[CatSnifferV3.1.pdf](https://github.com/ElectronicCats/CatSniffer/files/13299611/CatSnifferV3.1.pdf)

# Schematic v3.1

[CatSnifferV3.pdf](https://github.com/ElectronicCats/CatSniffer/files/13299628/CatSnifferV3.1.pdf)

# Schematic v2.X

[CatSnifferV2.pdf](https://github.com/ElectronicCats/CatSniffer/files/13299635/CatSnifferV2.pdf)

# Schematic v1.2

[CatStickV1.2.pdf](https://github.com/ElectronicCats/CatSniffer/files/13299641/CatStickV1.2.pdf)

# Schematic v1.0

[CatStickV1.pdf](https://github.com/ElectronicCats/CatSniffer/files/13299642/CatStickV1.pdf)