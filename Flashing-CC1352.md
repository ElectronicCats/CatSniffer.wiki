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

5. Write down the next code line: `python cc2538-bsl.py -h`.

[[assets/foto55.jpg]]
