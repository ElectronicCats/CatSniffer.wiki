In this section the user will learn how to create their own .hex file. 

There are some prerequisites to make your .hex files compatible with CatSniffer:

* Download and Install CCS 12.2.

* Download and install [SimpleLink CC13X2 and CC26x2 SDK 3.40.00.02](https://www.ti.com/tool/download/SIMPLELINK-CC13X2-26X2-SDK/3.40.00.02).

Now that all the enviroment it's ready, follow the next stepts to build your own .hex file:

1. Open CCS and select the _firmware_TI_PACKET_SNIFFER_ folder as your workspace.

[[/assets/foto69.jpg]]

2. When CCS run with the new workspace, go to _Window > Preferences > Code Composer Studio > Products_. In discovered prodcuts select **4.40.4.04** and click "install", then select the path where it was installed. The SimpleLink will be added and now the projects could be opened and build. 

[[/assets/foto70.jpg]]


3. Go to _Import Project_ and in browse section select the folowing path: _C:\path\CatSniffer\firmware_TI_PACKET_SNIFFER\sniffer_fw_. Then select this **CC1352P1LP**.




