#Getting Started

#Installing DySense
Currently there's no stand-alone executable or installation tool.  
###Install From Source
 * Install Python 2.7
 * Install setuptools https://pypi.python.org/pypi/setuptools#installation-instructions
   * If on Windows follow the [Windows (Simplified)] instructions of simply downloading and running ez_setup.py
 * In a command shell navigate to the base DySense folder (e.g. C:/Users/AccountName/Documents/DySense) and run "setup.py install" (or "setup.py develop" if you'll be making changes)
 * Look at the output. If any dependency (e.g. pyzmq) failed to installed then you'll have to go out and install it yourself.
 * Download and install PyQt4. This can't be installed automatically using the setup.py file.
   * Make sure to download the 32 or 64 bit that's consistent with what version of python you have installed. If you're not sure which python version you have you can tell from one of the top two answers here http://stackoverflow.com/questions/1405913/how-do-i-determine-if-my-python-shell-is-executing-in-32bit-or-64bit-mode-on-os.
 * Run "dysense_ui.py" which should launch the main window.
 * Optionally you can create a shortcut on your Desktop to the "dysense_ui.py" file

#Using DySense
The following section details the process of setting up a test configuration to familiarize yourself with the program. A "configuration" is simply a set of sensors and other information that get saved to a single file and can be re-loaded the next time you run the program.  The test configuration will be 2 sensors, neither of which require any hardware.

##Sensor Setup

###Adding Test GPS
The Test GPS sensor reads NMEA messages from a text file instead of from an actual GPS receiver.

On the Main Menu click the Add Sensor button.  A new dialog should appear.  First we must select the type of sensor we want to add.  Select 'gps_nmea_test' from the drop down list then type 'test-gps' in the Name field.  Normally in the ID box you would type the unique ID associated with the sensor you're using, which is usually the serial number.  However since this is a test sensor you can type 123 or some arbitrary number.  Finally click the "Add" button to actually add the new sensor.

*Note:* A sensor ID always follows the format type-tag.  So for our test GPS it would be GNSS-123. 

###Configuring Test GPS
The name of the sensor (e.g. test-gps) should now show up in the Sensor List on the left hand side of screen. Click on the name of the sensor and the Menu should now change to show the Sensor View for our new sensor.  Next we need to choose the text file for the sensor to read NMEA messages from.  In the base DySense folder there's a sub-folder called 'nmea_logs', navigate to this directory and inside there should be a file called 'square.txt'.  We need to copy the full path to this file to the clip board.  In Windows Explorer you can hold down the Shift key and right click on the file and select 'Copy as path'.  Next go back to DySense and in the top right hand corner (once you've clicked on test-gps) there should be a field called "Test File Path".  Paste the full path to the square.txt file and manually remove and quotation marks at the beginning/end of the path.  You should be able to leave the rest of the settings at their default values.

For a description of the other parts of this form (Sensor Health, Message Center, etc) please see the Sensor Viewer wiki page. 

###Setting Up a Test Sensor
The Test Sensor is similar to the Test GPS, but instead of reading sensor data from a file it generates its own data (mostly random data).  

Follow the same steps for adding the Test GPS, but instead select test_sensor_python for the type, give it a name like 'test-sensor-1' and it doesn't matter what the ID is as long as it's not blank.  

You should now have 2 sensors in the Sensor List.  You don't need to change any of the test-sensor settings.

##Controller Setup
The Controller is what manages all the sensors and is in charge of the current 'session'.  More on this below.

###Entering Settings
First navigate back to the Main Menu and locate the Output Directory field.  There should be a button with three periods '...' that you should click on and select the base output directory where DySense will save all of the output.  Next in the Operator Name type in your first and last name.  For the Platform Name enter TEST and for the Platform Tag enter T123.  Similar to how sensor IDs have a type and tag, so do platforms.  The tag should usually be the serial number associated with the vehicle/station.  You can type anything in the experiment ID entry.  

For a description of the other settings (Controller Name, Surveyed, etc) please see the Controller Viewer wiki page.

###Selecting Sources
Next we need to select which sensors the Controller will use for it's official time/position sources.  On the Main Menu click the 'Select Sources' button and a new dialog will open.  In the Time box select 'test-gps' and in the Position box check the box next to 'test-gps'.  You can have more than one position source (for example if you had 2 accurate GPS's for determining yaw), but you can only have one UTC time source.  Click 'OK'.

##Saving Test Configuration
We can now save everything we setup to a single configuration file.  On the Main Menu click the Save Configuration button and a new dialog should appear.  Navigate to where you want to save your sensor configurations at, type in a file name and click save.  

##Re-Loading Test Configuration
Once you've successfully saved a configuration file, you can close and re-open the program.  In the Main Menu in the Configure Sensors box there should be an entry with a button with three periods '...'.  Select this button, select to your saved configuration file and click Open.  Next click the Load Config File button and you should have 2 sensors and all of your controller settings should be re-populated.    
