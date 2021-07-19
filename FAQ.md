In this section you will find questions and aswers to some of the problems that could exist in your process with CatSniffer.

### What if SmartRF Packet Sniffer 2 doesen't detect my board?
Many causes could be the responsable, here are some solutions:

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

### Why I got the next error: _unistd.h no such file or directory_?
