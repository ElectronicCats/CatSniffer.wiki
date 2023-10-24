### What is the CatSniffer?

The CatSniffer is a powerful and versatile tool for IoT hacking and wireless security research. It is a portable, battery-powered device that can be used to sniff and analyze packets from a variety of wireless protocols, including LoRa, Bluetooth, Zigbee, and WiFi.

### What are the features of the CatSniffer?

The CatSniffer has a number of features that make it ideal for IoT hacking and wireless security research, including:

* Support for a wide range of wireless protocols
* Ability to sniff and analyze packets in real time
* Ability to capture and save packets for later analysis
* Powerful filtering and analysis tools
* Easy-to-use interface

### What can I do with the CatSniffer?

The CatSniffer can be used for a variety of purposes, including:

* Debugging IoT devices
* Detecting security vulnerabilities in IoT networks
* Conducting performance testing of IoT networks
* Monitoring IoT traffic for malicious activity

### Where can I learn more about the CatSniffer?

You can learn more about the CatSniffer on the [CatSniffer website](https://electroniccats.com/store/catsniffer/).

### ERROR: Timeout waiting for ACK/NACK after `Synch (0x55 0x55)`

If you see this error when trying to load the python code, it means that your board is not in the bootloader.

![imagen](https://github.com/ElectronicCats/CatSniffer/assets/40640735/33bb7301-924e-49fa-b779-02202234578f)

### What if SmartRF Packet Sniffer 2 doesn't detect my board?
Many causes could be the responsible, here are some solutions:

1. Check if CatSniffer is plug correctly, if not then unplug the board and reconnect to the PC.

2. Be sure that the COM number it's the correct, if not then check on **Device Manager** and correct the port slected. 

3. Verify that the firmware _Serial Passthrough_ were correct uploaded, if not then upload it again (See [Serial Passthought ](https://github.com/ElectronicCats/CatSniffer/wiki/4.-Examples#serial-passthrough)).

4. Check that the **Baudrate** value of CatSniffer and SmartRF Sniffer are the same and if not, follow the next steps:

* On SmartRF Sniffer, go to _Options > Serial Port Settings_.

[[/assets/foto64.jpg]]

* In the option **Baud** with the select box put the value that your CatSniffer has, in this case is **921600**.

[[/assets/foto65.jpg]]

* The software will scan again and detect the board. In this way **baud** value it's the same on CatSniifer and SmartRF Sniffer.

[[/assets/foto66.jpg]]

### Why I got the error: _unistd.h no such file or directory_?

The cause of this error is that this file is for Linux OS, when you used Windows OS the system can not find this file and that's why this error appears. So don't worry, Zigbee2MQTT will work fine.

[[/assets/foto67.jpg]]

### Why CatSniffer can not connect with Zigbee2MQTT?

[[/assets/foto68.jpg]]

This problem could exist for differents causes, here are some posible solutions:

* Be sure that CatSniffer board were correctly connected to PC. Try unplug and plug in again.

* Check that CatSniffer has uploaded the _Serial Passthrough_. If not try to upload again the firmware.

* Verify that CatSniffer has the right COM number in _configuration.yaml_. If the COM number is wrong then change it by checking this value on **Device Manager**

* Confirm that CC1352 chip has been flashed with _CC1352P2_CC2652P_launchpad_coordinator_20210120.hex_ file. If it is not the case, flash the chip using the [Flashing CC1352](https://github.com/ElectronicCats/CatSniffer/wiki/Flashing-CC1352) section.


### What does this button do?

![CatSniffer-Bottons-01](https://user-images.githubusercontent.com/40640735/217364175-6e3af8df-e6b4-4fcd-9515-09ff02639f64.jpg)

