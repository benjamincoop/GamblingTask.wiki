## Installing
### Windows
1. Download the .zip file containing the source code and build files.
2. Extract to an accessible location using your preferred file archiver tool.
3. In the file explorer, navigate to the program executable. For example:
    > <path to extracted zip>/GamblingTask-main/GamblingTask-main/Gambling Task/bin/Debug
4. Start the program by running the executable file as you would any other on Windows.

### Raspbian/Linux
To install and run on a Linux machine, such as a Raspberry Pi:
1. Download the .zip file containing the source code and build files.
2. Extract to an accessible location using your preferred file archiver tool.
3. Install Dependencies (MonoDevelop) by running the following commands in the terminal:
    > sudo apt-get update
    > sudo apt-get install mono-complete
4. Navigate in the terminal to the program executable. For example:
    > cd <path to extracted zip>/GamblingTask-main/GamblingTask-main/Gambling Task/bin/Debug
5. If Mono was installed correctly, you should be able to start the program by using the command:
    > mono "Gambling Task.exe"

### Dispenser Installation
For the Dispenser script to execute correctly, run the following commands to install necessary dependencies:
> cd ~

> sudo pip install --upgrade adafruit-python-shell

> wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py

> sudo python raspi-blinka.py

> sudo pip install adafruit-circuitpython-motorkit

Note that some of these installations may take a long time to complete.

## Enabling Toolbar
The toolbar is hidden by default. Press 'alt' to show or hide the toolbar. Note that remote control is disabled when the toolbar is unhidden. Re-enabling remote control may require program restart.