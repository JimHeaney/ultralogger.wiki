# Downloading Data

To download data, you must first connect to the Ultralogger the same way you would if you were configuring it. See the [Configuration](https://github.com/JimHeaney/ultralogger/wiki/Configuration) page for more information. 

_Note: Forget to change units before the flight? Changing units and saving those changes before downloading data will automatically change them on the data output!_

To download data, send the USB command **d** to the Ultralogger. This will send a special character to clear the serial terminal (if your terminal program supports it), and then print the data as a CSV. Printing data can take a very long time, do not disturb the Ultralogger while it is downloading data. You can minimize the serial terminal and let it continue to work in the background. 

If the Ultralogger lost power before it detected the end of the flight, there may be a lot of 0s or data from old flights at the end of the data output. 

Once the data has been output to the terminal, the Ultralogger will prompt you if you want to clear the flight data. Before clearing the data, it is a good idea to check that the data from the past flight was fully and properly exported properly. One of the most common failures seen in data output is that it'll appear as if the top half of the data file is missing. The most likely cause for this is the scrollback in your serial terminal being set too low. 

Once you have verified the download, send the command **y** to clear data, or **n** to keep the data saved. If the data is cleared, the Ultralogger will take several minutes to clear the data, and will send a confirmation message in the serial terminal when it is finished. If the Ultralogger lost power before it detects the flight was finished, it will perform a more thorough full-memory wipe to remove any potential errors. This will take considerably longer. Once the data is cleared, or if the data was not cleared, the Ultralogger will return to its normal USB configuration state. 

While it is not necessary to clear the previous flight's data before flying again, it is strongly recommended. 

# Viewing Data

Once you have downloaded the data to the serial terminal, most users will want to move it into a spreadsheet editing software such as Excel or Calc to glean more useful information from it and/or to create charts and graphs. To do this, start by making a new text file in the file explorer, and give it a name. Once you create the file, open it in a basic text editor like Notepad. Then, select all the contents of the serial terminal (using CTRL + A or the equivalent mouse shortcut), and copy/paste it all into the text file. If your serial terminal does not support the clear scrollback command, you may need to remove some content from the top of the file until the header printer by the Ultralogger is at the top of the file. You will also have to do this at the end of the file, to remove the prompt to clear the data. 

Once all the data is in the text file, you can convert it to a CSV, so that spreadsheet software automatically recognizes it. To do this, simply hit "Save As" in your text editing software and choose "Comma-Separated Values" or "Comma-Deliminated Values" from the file type dropdown. If your text editor does not support changing the file type, you can manually change the file type by renaming the file how you normally would, but replace the ".txt" at the end with ".csv". 