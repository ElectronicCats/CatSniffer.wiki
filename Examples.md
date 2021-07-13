# Serial Passthrough
As mentioned before, CatSniffer integrated a SAMD21E18 microcontroller, wich is used as a communication bridge with CC1352. So it's neccesary to have an excellent data passthought. 

For this example serial communication will be tested and cheking it's working fine.

To start, follow the next directory path to find “SerialPassthrough.ino”. _CatSniffer_ → _FirmwareSAMD_ → _SerialPassthrough_. When it's open it will appear a windows as the image below.

[[/assets/foto2.jpg]]

To understand properly how does this firmware works, an explanation will be given.

The first variable that appears is call **baud** (it indicates the data transmission speed between two or more devices). This variable plays an important rol because some of the TI applications needs an specific value of Baudrate (it's necessary to search wich value of bauderate will work with your necessities).

[[/assets/foto3.jpg]]

In the next section (_setup_) the initialation of "Serial" and "Serial1" ports it's done with the value that **baud** has. **Serial** it's the microcontroller SAMD21E18 that receives/transmits information, **Serial1** it's a second device (in this case is CC1352 chip) that receives/transmits information to SAMD21E throught TX,Rx pins.


[[/assets/foto4.jpg]]

In _loop_ section begins the communication between SAMD21 and CC1352, always checking if "Serial" port it's receiving information form "Serial1" port so it can transmit information and vice versa  

[[/assets/foto5.jpg]]

As final part in this example, firware auto adjust the **baud** value if it's necessary. It will check if the baud value on "Serial" port is equal as the application expect. If the value is different, then assigns the new vale to **baud** and initizalice the serial ports with this new value so the communication can continue. 

[[/assets/foto6.jpg]]

# Serial Passthrough with Bootloader

This example will be a combination of the previous example, adding a function that allows the CC1352 enter in bootloader mode. This action will allow the user flash CC1352 chip with own firmwawres.

The firmware of this example will be found by following the next directory path: _CatSniffer → FirmwareSAMD → SerialPassthroughwithboot_. When onpen the example, the next windows will appear.

[[/assets/foto7.jpg]]



