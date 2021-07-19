This section it's a reference for the user to flash the CC1352 and then can upload own firmware into the chip.

## Flashing with Python 
Using Python as a flashing tool it's easy, follow the next stepts to get ready:

1. Download Python using the following link: https://www.python.org/downloads/. Look for the SO of your preference, in this case we use Windows. 

[[assets/foto51.jpg]]

2. When the dowload finishes, install the software and that the installation ends. Some plugins are required, on the search bara write "CMD" and execute the application as administrator.

[[assets/foto52.jpg]]

3. Execute the following line codes to install the plugins:

* `pip install pyserial`
* `pip insall intelhext`
* `pip install python-magic`

[[assets/foto53.jpg]]

4. When the installation finish, open a new "cmd" window or clean the console with `cls`. Then go to the next path: _CatStick -> cc2538-bsl_ 

[[assets/foto54.jpg]]

5. Write down the next code line: `python cc2538-bsl.py -h`. The menu of the script will apear.

[[assets/foto55.jpg]]

6. To continue with the process you need to know wich COM port number has been asigned to your CatSniffer. Go to _Device Manager_ and look for your CatSniffer device. For this example COM39 it's what we looking for.

[[assets/foto56.jpg]]

7. Upload the firmware **Serial Pass Through con Bootloader** to your CatSnifer so the CC1352 chip could enter in bootloader mode.

8. Return to the "cmd" console and write `python cc2538-bsl.py -p COM39`. The comand `-p` is used to open the port, if the port opened then the connection was succeful. 

[[assets/foto57.jpg]]

9. Push the _reset_ button on your CatSniffer and then write in console `python cc2538-bsl.py -e -w -v -p COM39 sniffer_fw_CC1352R.hex`. the comand `-e` erease the memory and then `-w` write on the chip and `-v` verify the image, the last parameter is the name of the file with extension. The .hex file must be on the folder **cc2538-bsl**.

[[assets/foto58.jpg]]

10. This was the procedure to flash the CC1352 with python.

## Flashing with Flash Programer 2 from TI
In this subsection another option to flash your CC1352 is shown. Using in this case a software from Texas Instruments, follow the next tutorial to flash the chip:

1. Following th next link: https://www.ti.com/tool/FLASH-PROGRAMMER#downloads download and install this software.

[[assets/foto59_0.jpg]]

2. Upload the firmware _SerialPassThroughwithboot.ino_ to your CatSniffer.

3. Run _Flash Programer 2_ and you will see a window like below.

[[assets/foto59.jpg]]

4. On the left bar **Coneted Devices** will appear all the devices connected to the PC, look for your CatSniffer COM and then in the option **unknown**, select the target chip. In this case it will be **CC1352R**

[[assets/foto60.jpg]]

5. The next step is to choose the ".hex" file, click on **Browse** and then select the .hex file.

[[assets/foto61.jpg]]

6. When the .hex file it's selected, mark the box of **Erease, Program and Verify**. When everything it's prepared click on the blue _play_ button to flash your CC1352.

[[assets/foto62.jpg]]

7. When the flash finishes, the green bar below will indicated that the process was succesful. 

[[assets/foto63.jpg]]

8. Now you ready to work with your CatSniffer. Enjoy!



 