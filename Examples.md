# Serial Passthrough
As mentioned before, CatSniffer integrated a SAMD21E18 microcontroller, wich is used as a communication bridge with CC1352. So it's neccesary to have an excellent data passthought. 

For this example serial communication will be tested and cheking it's working fine.

To start, follow the next directory path to find “SerialPassthrough.ino”. _CatSniffer_ → _FirmwareSAMD_ → _SerialPassthrough_. When it's open it will appear a windows as the image below.

[[/assets/foto2.jpg]]

To understand properly how does this firmware works, an explanation will be given.

The first variable that appears is call **baud**

La primera variable declarada es  “Baud” (esta indica la velocidad de transmisión de datos entre dos dispositivos). Esta variable es importante para comunicarnos con ciertas aplicaciones de TI, debido a que se debe trabajar con un valor específico de Baudrate (deberá investigar cual es la que más se acople a sus requerimientos).
