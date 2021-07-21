In this section the user will learn how to create their own .hex files. 

There are some prerequisites to make your .hex files compatible with CatSniffer:

* Download and install [Code Composer Studio 12.2.0.00009](https://software-dl.ti.com/ccs/esd/documents/ccs_downloads.html)

* Download and install [SimpleLink CC13X2 and CC26x2 SDK 3.40.00.02](https://www.ti.com/tool/download/SIMPLELINK-CC13X2-26X2-SDK/3.40.00.02).

When the installation of both software were finished, follow the next steps to build hex file:

1. Create a new folder inside of _firmware_TI_PACKET_SNIFFER_ folder or anywhere you like. Here is an example, this new folder will be our workspace.

[[/assets/foto69.jpg]]

2. Open CCS and choose this new folder for workspace.

[[/assets/foto70.jpg]]

3. When CCS runs, go to _Window > Preferences_.

[[/assets/foto71.jpg]]

4. Now go to _Code Composer Studio > Products_.

[[/assets/foto72.jpg]]

5. Select in **Discovered products** the _SimpleLink CC13x2 26x2 SDK_ and press install. Choose the path where SDK were installed and click on **Apply and Close**.

[[/assets/foto73.jpg]]

6. Now select the option **Import Project**, in the window choose the option **Select search-directory** and browse the next path: 
_C:\path\CatSniffer\firmware_TI_PACKET_SNIFFER\sniffer_fw\ide\cc1352p1lp\ccs_. Select the option _sniffer_fw_ and click on **finish**.

[[/assets/foto74.jpg]]

7. When the project finish to import, do a right click on the project **sniffer_fw** and go down to properties.

[[/assets/foto75.jpg]]

8. In **Properties** window go to _Arm Hex Utility_ and mark the option _Enable Arm Hex Utility_, click on **Apply and Close**.

[[/assets/foto76.jpg]]

9. Now go to **ccfg.c** file and change the next values to enable the bootloader mode on CC1352:

* `SET_CCFG_BL_CONFIG_BOOTLOADER_ENABLE...............0xC5`
* `SET_CCFG_BL_CONFIG_BL_LEVEL.........................0x0`
* `SET_CCFG_BL_CONFIG_BL_PIN_NUMBER...................0x0F`
* `SET_CCFG_BL_CONFIG_BL_ENABLE.......................0xC5`

[[/assets/foto77.jpg]]

10. To build the project, do a right click on the **sniffer_fw** and then **Build Project**. and wait till it finish.

[[/assets/foto78.jpg]]

11. The hex file will appear on the path: _C:\path\CatSniffer\firmware_TI_PACKET_SNIFFER\Build Example\sniffer_fw\Debug_


[[/assets/foto79.jpg]]

Now you are ready to creat your own hex files and upload to CatSniffer.

