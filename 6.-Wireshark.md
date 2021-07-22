"Wireshark is the world’s foremost and widely-used network protocol analyzer. It lets you see what’s happening on your network at a microscopic level and is the de facto (and often de jure) standard across many commercial and non-profit enterprises, government agencies, and educational institutions." 

TI recommend to install this software first, so while the SmartRF Packet Sniffer 2 installation is in progress, Wireshark will be detected and easily link to SmartRF Packet Sniffer 2.

# Intallation of Wireshark

Follow the next steps to install Wireshark:

1. Download Wireshark throught the next link: https://2.na.dl.wireshark.org/win64/all-versions/

2. Look for Wireshark version 3.0.x and download it. We recommend to download the last version (3.0.14), because the SmartRF plugs are only compatible with 3.0.x versions.

[[/assets/foto14.jpg]]

3. When the download finishes, excecute the .exe file and install the software.

4. It's important that the installation must be in the default path, so SmartRF Packet 2 can look for it and copy dissector plugins to Wireshark.

[[/assets/foto15.jpg]]

5. Intall all the complements that Wireshark recommend.

[[/assets/foto16.jpg]]

[[/assets/foto17.jpg]]

6. Once the Wireshark installation finish, proceed with the SmartRF Packet 2 installation.

# Connect Wireshark
To transfer data from SmartRF Sniffer Agent to Wireshark, follow the next steps:

1. Open Wireshark and go to _Help -> About Wireshark_

[[/assets/foto32.jpg]]

2. On **About Wireshark** window go to _Plugins_. Check if the next plugs are in the folder:

* ti802154ge-x(86/64)-2x.dll
* tirpi-x(86/64)-2x.dll
* ti-ble-packet-info-x(86/64)-2x.dll

[[/assets/foto33.jpg]]

3. If the plugins are in, proceed to open SmartRF Sniffer 2.

4. Select _Options -> Data Output_

[[/assets/foto17_1.jpg]]

5. When the _Data Output_ window appear, check the option **Use Pipe(Vista or higher)**

[[/assets/foto17_2.jpg]]

6. Create a new Wireshark desktop shortcut and open the propierties. Modify the section **Target** like this: C:\<path>\wireshark.exe" -i\\.\pipe\tiwspc_data -k 

[[/assets/foto17_3.jpg]]

7. Run Whireshark from the new shortcut and capture the data that sends SmartRF Sniffer Agent.

