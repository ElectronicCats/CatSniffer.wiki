# Download Arduino IDE

The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions, and a series of menus. It connects to different boards’ hardware to upload programs and communicate with them.

You need to download and install Arduino IDE,  you can find it here at different O.S.
https://www.arduino.cc/en/software

After installing Arduino IDE you will see the next window

[[/assets/foto0.jpg]]

# Install Electronic Cats Boards in Manager Arduino
After you have the Arduino IDE, you will have to install our boards, don't worry it is nothing to write home about, here is a quick guide on how to install them:

## Installation Instructions
### Install SAMD support
You must install the boards SAMD of Arduino(version 1.6.11 o later)
In the menu bar select tools --> boards --> Board Manager --> Arduino SAMD Boards 32 bit M0.

[[/assets/foto0_1.jpg]]

In the search bar write "SAMD" and then you can see the boards, click on install and wait to finish.

[[/assets/foto0_2.jpg]]

### Install "Electronic Cats" support
To add board support for our products, start Arduino and open the Preferences window (File > Preferences).

[[/assets/foto0_3.jpg]]

Now copy and paste the following URL into the 'Additional Boards Manager URLs' input field:
https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json

[[/assets/foto0_4.jpg]]

* If there is already an URL from another manufacturer in that field, click the button at the right end of the field. This will open an editing window allowing you to paste the above URL onto a new line.
* Press the "OK" button.
* Open the "boards manager" that is in tools --> Board --> board manager.
* Now write "Electronic Cats" (without quotes) in the search bar.
* Click in install, wait for the installation finish and only close the window.

[[/assets/foto0_5.jpg]]

In tools --> Boards, scroll down in the boards list you can see the Electronic Cat´s boards.

[[/assets/foto1.jpg]]






