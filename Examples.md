# Serial Passthrough
As mentioned before, CatSniffer integrated a SAMD21E18 microcontroller, wich is used as a communication bridge with CC1352. So it's neccesary to have an excellent data passthought. 

For this example serial communication will be tested and cheking it's working fine.

To start, follow the next directory path to find “SerialPassthrough.ino”. _CatSniffer_ → _FirmwareSAMD_ → _SerialPassthrough_. When it's open it will appear a windows as the image below.

[[/assets/foto2.jpg]]

To understand properly how does this firmware works, an explanation will be given.

The first variable that appears is call **baud** (it indicates the data transmission speed between two or more devices). This variable plays an important rol because some of the TI applications needs an specific value of Baudrate (it's necessary to search wich value of bauderate will work with your necessities).
