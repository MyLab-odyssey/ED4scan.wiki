Hints how to set up the Arduino-IDE, install the project files and program the Arduino
(other languages: [[DE|Installation_DE]])

1. Download the Arduino-IDE for your operating system from [arduino.cc](https://www.arduino.cc). Follow the instructions and [get started](https://www.arduino.cc/en/Guide/HomePage).

2. Launch the Arduino-IDE and get used to it. Load an example (like blink sketch), connect the controller board and upload the program.

3. When familiar with your tools, download the [ED4scan Repo](https://github.com/MyLab-odyssey/ED4scan/archive/master.zip) and unzip it. Copy the content - the file structure within the arduino folder should look like this:
<p align="left">
<img  src="pictures/ED4scan_folder_structure.png" /><p/>

4. If the Arduino-IDE was running close and reopen it. Load the ´ED4scan.ino´ sketch.

5. Edit the `boolean const FASTCHG = false;` in file `_OBL_dfs.h` to your needs (`false` for 7kW charger and `true` for the 22kW option). Then compile and flash it.

6. [[Analyze your battery|Use-ED4scan]]...
