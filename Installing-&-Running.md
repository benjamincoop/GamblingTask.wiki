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
    > echo "deb http://download.mono-project.com/repo/debian raspbianstretch main" | sudo tee /etc/apt/sources.list.d/mono-official.list
    > sudo apt-get update
    > sudo apt-get install mono-devel --yes --allow-unauthenticated
4. Navigate in the terminal to the program executable. For example:
    > cd <path to extracted zip>/GamblingTask-main/GamblingTask-main/Gambling Task/bin/Debug
5. If Mono was installed correctly, you should be able to start the program by using the command:
    > mono "Gambling Task.exe"

## Running
On the toolbar, click Phase > Start/Stop to begin running trials with the current settings, or to stop the currently running trials.