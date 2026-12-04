# Overview

**CatSniffer** is an innovative, multiprotocol, multiband circuit board for sniffing, communicating, and attacking IoT (Internet of Things) devices. It was designed as a highly portable USB stick that integrates TI CC1352, Semtech SX1262, and Microchip SAMD21E17 (V1.x and V2.x)/RP2040 (V3.x). This board is a Swiss Army knife for IoT security researchers, developers, and enthusiasts. It's highly versatile and compatible with a wide array of software.

> [!WARNING] 
> CatSniffer is a wireless penetration testing tool intended solely for authorized security audits where applicable laws and regulations permit such usage. Before using this tool, it is essential to ensure compliance with all relevant legal requirements and obtain appropriate permissions from the relevant authorities. Electronic Cats/PWNLab holds no responsibility for any unauthorized tool use or resulting damages.

## Board Anatomy

<p align="center">
  <img src="https://github.com/ElectronicCats/CatSniffer/assets/139595394/3306c400-22ab-4c4b-b6fd-c26df9aac00a">
  <br><i>CatSniffer V3 Anatomy </i></br>
  <img src="https://user-images.githubusercontent.com/40640735/217364175-6e3af8df-e6b4-4fcd-9515-09ff02639f64.jpg" />
  <br><i>CatSniffer V1 & 2 Anatomy</i></br>
</p>

## Block Diagram

```mermaid
---
title: v3.x Block Diagram
---
flowchart LR
    A[USB] --- B[RP2040]
    B-- SPI --- C[SX1262] ---E
    B-- Serial ---D[CC1352P7]
    B-- JTAG ---D---E
    B-- GPIOs ---E[RF Switch]
```

```mermaid
---
title: v1.x/v2.x Block Diagram
---
flowchart LR
    A[USB] --- B(SAMD21E17)
    B-- SPI --- C[SX1262] ---E
    B-- Serial ---D[CC1352P] ---E
    B-- GPIOs ---E[RF Switch]
```

## Technologies

CatSniffer can operate in 3 different technologies:
- LoRa
- Sub 1 GHz
- 2.4 GHz

### Compatible Protocols

Compatible Protocols:
- Thread
- Zigbee
- Bluetooth 5 Low Energy
- IEEE 802.15.4g
- 6LoWPAN (Work in progress)
- Sub-1 GHz and patented systems (Work in progress)
- LoRa/LoRaWAN
- Wi-SUN (Work in progress)
- Amazon Sidewalk (Work in progress)
- mioty® (Work in progress)

## Compatible Software

CatSniffer can work with a variety of first- and third-party software like
- [**Catnip**](https://github.com/ElectronicCats/CatSniffer/wiki/01.-Catnip) (Recommended)
- Cativity (Catnip integrated)
- Sniffle (Catnip integrated)
- Texas Instruments' Smart RF Packet Sniffer 2 
- Ubiqua Protocol Analyzer
- zigbee2mqtt
- Z-Stack-firmware

## Technical Specifications

<table>
  <thead>
    <tr>
      <th colspan="3">Board</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td colspan="2">CatSniffer</td>
    </tr>
    <tr>
      <th colspan="3">Version</th>
    </tr>
    <tr>
      <td>V1</td>
      <td>V2</td>
      <td>V3</td>
    </tr>
    <tr>
      <th colspan="3">Microcontroller</th>
    </tr>
    <tr>
      <td><a href="https://onlinedocs.microchip.com/oxy/GUID-22527069-B4D6-49B9-BACC-3AF1C52EB48C-en-US-21/index.html">SAMD21E18A</a></td>
      <td><a href="https://onlinedocs.microchip.com/oxy/GUID-22527069-B4D6-49B9-BACC-3AF1C52EB48C-en-US-21/index.html">SAMD21E18A</a></td>
      <td><a href="https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-1-rp2040-datasheet.pdf?disposition=inline">RP2040 (Dual-core ARM Cortex M0+)</a></td>
    </tr>
    <tr>
      <th colspan="3">RF Communication</th>
    </tr>
    <tr>
      <td colspan="3"><a href="https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/RQ000008nKCH/hp2iKwMDKWl34g1D3LBf_zC7TGBRIo2ff5LMnS8r19s">SX1262 LoRa Transceivers</a></td>
    </tr>
    <tr>
      <td><a href="https://www.ti.com/lit/ds/symlink/cc1352r.pdf?ts=1792605030667&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FCC1352R">CC1352R multiband wireless MCU</a></td>
      <td><a href="https://www.ti.com/lit/ds/symlink/cc1352p.pdf?ts=1792605087177&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FCC1352P">CC1352P multiband wireless MCU</a></td>
      <td><a href="https://www.ti.com/lit/ds/symlink/cc1352p7.pdf?ts=1695751404524&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FCC1352P7%253Futm_source%253Dgoogle%2526utm_medium%253Dcpc%2526utm_campaign%253Depd-null-null-GPN_EN-cpc-pf-google-wwe%2526utm_content%253DCC1352P7%2526ds_k%253DCC1352P7%2526DCM%253Dyes%2526gclid%253DCjwKCAjwgsqoBhBNEiwAwe5w06X253EPyg3Rsym66zMnJBIE7DvImc5pmMNvJZkujitI_28IG7wIrBoCz1MQAvD_BwE%2526gclsrc%253Daw.ds">CC1352P7 multiband wireless MCU</a></td>
    </tr>
    <tr>
      <th colspan="3">Compatible antennas</th>
    </tr>
    <tr>
      <td colspan="2">868/915 MHz up to 12 dBm (CC1352)</td>
      <td>868/915 MHz up to 13 dBm (CC1352P7)</td>
    </tr>
    <tr>
      <td colspan="3">868/915 MHz LoRa up to 22 dBm (SX1262)</td>
    </tr>
    <tr>
      <td colspan="3">2.4 GHz up to 5 dBm</td>
    </tr>
    <tr>
      <th colspan="3">Power &amp; Logic</th>
    </tr>
    <tr>
      <td>I/O Voltage</td>
      <td colspan="2">3.3V</td>
    </tr>
    <tr>
      <th colspan="3">Dimensions (without the antenna)</th>
    </tr>
    <tr>
      <td>Width</td>
      <td colspan="2">20 mm</td>
    </tr>
    <tr>
      <td>Length</td>
      <td colspan="2">112 mm</td>
    </tr>
  </tbody>
</table>

## Downloadable resources

<table>
  <thead>
   <tr>
      <th colspan="3">CAD Files</th>
    </tr>
    <tr>
      <td colspan="1"><a href="https://github.com/ElectronicCats/CatSniffer/releases#release-v1.2"><b>V1</b></a></td>
      <td colspan="1"><a href="https://github.com/ElectronicCats/CatSniffer/releases#release-v2.0"><b>V2</b></a></td>
      <td colspan="1"><a href="https://github.com/ElectronicCats/CatSniffer/tree/master/hardware"><b>V3</b></a></td>
    </tr>
    <tr>
     <th colspan="3"><a href="https://github.com/ElectronicCats/CatSniffer/tree/master/cases"><b>3D cases files</b></a></th>
    </tr>
  </thead>
</table>

## Bootloader Mode

It is important to understand how to put each MCU in bootloader mode, since each one works differently.

### RP2040

<p align="center"> <img src="https://github.com/ElectronicCats/CatSniffer/assets/139595394/a08f5724-6a78-49b3-b9c4-6663c470f057" width=90% /> <br><i>Bootloader Mode RP2040</i></br>
</p>

Having the RP2040 in bootloader mode is needed to load firmware using the `.UF2` method.

### SAMD21

To enter bootloader mode in the CatSniffer V1.X and V2.X simply double tap the RESET1 button on the board.

### CC1352P7

<p align="center"> <img src="https://github.com/ElectronicCats/CatSniffer/assets/139595394/b327423f-958e-4eea-bf0c-5da9036036a7" width=90% /> <br><i>Bootloader Mode CC1352</i></br>
</p>

With the current version of Catnip Uploader, it is not necessary to put the board in the bootloader manually. The RP2040/SAMD21 will put the CC1352P7 in bootloader mode. 
