## Connecting via USB

All settings for the Ultralogger are configured over USB. To begin, connect the Ultralogger to your computer with a Micro USB cable. Once connected to your computer, flip the power switch on the Ultralogger. The red LED should turn on by the USB port, indicating that the battery is charging. When the LED turns green, the battery is fully charged.

While most computers will work with the Ultralogger automatically, some operating systems do not include the drivers for it by default. If you are unable to connect to the Ultralogger, follow [this guide by Sparkfun](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them) to install the CH340 USB driver. 

If the Ultralogger is connected properly and the drivers are working, you should be able to find a USB device called "USB-SERIAL CH340" in the device manager (on Windows) or system information (on Mac). Make sure to note the port name or number, we will need this for connecting to the Ultralogger. 
<p align="center">
  <img src="https://user-images.githubusercontent.com/20119374/205346525-681c0e55-fda6-4a4b-b9c4-ee8495e52a35.png">
</p>

To interface with the Ultralogger, you will need a serial terminal program. There are many options out there, and most will work. If you already have a preferred serial terminal you can skip this section. If you have not used a serial terminal before, my recommendation is PuTTy. PuTTy can be [downloaded for free online](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), and the setup is fairly straightforward. Once you open and install the program, there are a few settings we need to configure to make it work properly. First, select "Serial" on the main page, and enter the COM port number/name found in the previous step. In the text field to the right, enter the serial data speed, which is 115200. After this, on the left side under "Categories", click on "Terminal", and select "Force On" for both of the options at the bottom. The last setting to configure is under "Window", set the "Lines of scrollback" to a very high number, like 50,000 or so. While increasing this number makes the terminal run slower, it is necessary to ensure that all flight data is downloaded properly. When you are all done, you can save these settings as a preset back on the main "Session" menu by entering a name and hitting the "Save" button on the side. Then in the future, click on the name and hit the "Load" button. When ready, hit the "Open" button to connect to the Ultralogger.
<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/20119374/205348368-6a6f292d-d2d8-453c-872c-427ecc37d810.png">
  <img width="350" src="https://user-images.githubusercontent.com/20119374/205349060-235c1410-99ad-4018-a0f1-6e15906e29a9.png">
  <img width="350" src="https://user-images.githubusercontent.com/20119374/205349118-348150f1-77bb-4b1e-9c53-d969ceedb208.png">
</p>

Commands can now be sent to the Ultralogger through the terminal. Simply write the command (as listed below in the "USB Commands" section) in your terminal and press enter. It is important to note that the commands below are case-sensitive, and entering them incorrectly will result in an error.

When you are done configuring/charging the Ultralogger, you can either flip the switch or unplug it from the computer, and then continue on to using the Ultralogger. See the section [Flight Preparation & Rocket Integration](https://github.com/JimHeaney/ultralogger/wiki/Flight-Preparation-&-Rocket-Integration) for more details.

## USB Commands

**c**: Report the current acceleration, altitude, and temperature.

**d**: Clear the terminal, and download flight data. See [Download Data](https://github.com/JimHeaney/ultralogger/wiki/Downloading-Data) for more information. 

**e**: Forcibly exit settings while still connected to USB. For debug purposes only. Future firmware versions will likely remove this command.

**f**: Set the units to feet/Fahrenheit.

**g**: Change altitude offset mode to above ground level. The most recent version of the firmware does not support this command. 

**h xxx**: Set the liftoff altitude threshold to xxx feet/meters. Accepts whole numbers only. Set to 0 to disable. The units used are the current **saved** units preference, so you must change the units, save settings, then change this setting. 

**l xxx**: Set the liftoff acceleration threshold to xxx g. Accepts whole numbers only. Set to 0 to disable.

**m**: Set the units to meters/Celsius.

**o**: Change altitude offset mode to above sea level.

**r xxx**: Set the data milliseconds between measurements. Values up to 50 work (20Hz). Setting this to 0 will make the Ultralogger record as fast as possible, but may result in inconsistent time between measurements. 

**s**: Save settings.

**v**: Report the current battery voltage.