Developing a driver for a new type of sensor isn't too difficult, especially after you've already done it once.  It does require being able to run the program from the source code, so if you've only been using the pre-built DySense.exe you'll need to follow the instructions in the Getting Started page for Installing from Source.   Creating a new driver involves three steps which are explained in the sections below.

## Describing Metadata
The first step is to add a new entry to the file  
dysense/metadata/sensor_metadata.yaml  

which is described in the Metadata wiki page.  The easiest thing to do is to copy and paste the metadata for an existing sensor, and then modify it to match your sensor.

## Developing New Sensor
Next you'll need to consider what programming language you're going to use.  If you have a choice, then you should strongly consider writing your driver in python.   Python drivers can run as threads instead of processes, and so they are much easier to debug if something isn't working.    

All of the generic sensor methods/data are contained in an abstract class called SensorBase.  This class contains the protocol to talk to the rest of the program, and it also contains the main thread loop, which is explained more below.   At the time this wiki page was last updated, the base class is implemented in both Python and C\#.  These files are located at
dysense/sensor_base/  
 
If you don't have a choice and must use a language beside these, then you first need to port the base class to that language.  It's not difficult, but it does take a little time.    See the Other Considerations section at the bottom of the page if you need to do this.

Next you need to have a basic understanding of what's going on in the SensorBase class.   The best way to do this is to look through the class (dysense/sensor_base/) and locate the run() method.  This is the first method that runs, and continues running until the driver is closed.   This method contains two different loops that (usually) run at different rates.  

 * The first loop is in charge of receiving/handling messages from the SensorController, and for keeping the driver responsive.  
 * The second loop is in charge of reading data from the sensor, reporting it, and updating the state of the sensor. 

You'll notice there are several methods that are called in the run() method that are not implemented in the base class.   For example setup(), request_new_data(), read_new_data(), close(), etc.  The idea is that your sensor driver will override these methods to interact with actual sensor hardware and report new data.   You can think about them as hooks that are automatically called at the correct time by the run() method.  If you haven't done so already, it's probably easiest to understand this by looking through an existing sensor driver, for example _test_sensor_python_ located at dysense/sensors/test/.

The most important thing to keep in mind is that the second loop (the one that request/reads new data) must not block so long that the first loop doesn't have time to run.  This means it's very important to use a timeout whenever you're waiting for new data.  The _max_read_new_data_period_ field of the SensorBase class is the value of how long you're allowed to take when reading data.   The IRT_UE driver located at sensors/irt/irt_ue.py has a good example of how to do this.   In the setup() method it sets the read timeout of the serial port to never be longer than _max_read_new_data_period_.  It also sets the write timeout on the serial port so it doesn't block forever if something goes wrong, for example the sensor is unplugged.

If you read the description for the read_new_data() method, you'll see that it needs to return the current state of the driver (e.g. normal, error, timed_out, etc).  This brings up an interesting point about whether the driver is returning _timed_out_ because 
 1. The driver didn't receive data from the sensor OR
 2. The timeout occurred because the first loop needs to run.

The logic for determining this is contained in the SensorBase class, which means you don't need to do anything special, you just need to be aware that's how things work.  This is really the only tricky part, and you may need to read the last couple paragraphs a few more times, while also looking at the IRT_UE example, for it to make sense.   

There are cases where you may not want this added logic, and you want it so if the driver says it's timed-out, then it's actually timed-out.  In this case simply set the _decide_timeout_ field to False.

Next it's important to determine what sensor characteristics you're dealing with, and how that corresponds to setting up the SensorBase class.  After you get done reading the following sections you should start writing your sensor driver.  Assuming you're not using a new language, the easiest thing is to copy-paste an existing driver and then modify it. 

### Request-Type
There are some sensors (for example the IRT_UE sensor) that require a request to be sent before the sensor returns data.   The run() method can automatically call the request_new_data() and read_new_data() methods at a consistent rate by 
 1. Setting the _desired_read_period_ field to the rate you want to read data at
 2. Setting the _throttle_sensor_read_ field to True

The other type of sensor just constantly sends out data (for example the Greenseeker NVDI sensor).  For these types of sensors only the read_new_data() method needs to be implemented.   These types of sensors should **set the _throttle_sensor_read_ field to False** which will allow the read_new_data() method to control how often it's run (the SensorBase will try to run it as fast as possible).   This is usually done by blocking until new data is received.    Since the _desired_read_period_ field is no longer used to determine how fast to call the read_new_data() method,  it is only used to determine when to complain about not receiving data.  So if you're expecting data from the sensor at around 10Hz, instead of setting the _desired_read_period_ to 0.1 seconds, you could set it to 1 second to complain about not receiving data after 1 second.   

### Time Source
Some sensors (like GPS) produce UTC time-stamps, rather than requiring them.  If this is the case for your sensor then set the _wait_for_valid_time_ field to False. 

### Data vs. Files
Some sensors just deal with simple data (int, strings, floats, etc), while some also require that files be saved, for example camera images.   In this case it's a good idea to have an _output_data_directory_ metadata setting so the user can provide a directory to save images.   The _default_data_directory_ field of the SensorBase class should be set to this user-provided directory.  Once a session starts, however, the controller with send a new directory location where all the data should be stored for that session.  This automatically created directory path will be set to the _override_data_file_directory_ field.  As far as your driver is concerned, it should use the _current_data_file_directory_ property of the SensorBass class, which will return the session directory if there is one, or the default directory otherwise.   The driver is in charge of actually creating the directory if doesn't exist before saving files there.  The kinectv2_msdk has a good example of this. 


## Telling DySense Driver Location
The last step is to open the file 
dysense/core/sensor_creation.py

and you should see a lot of conditional statements in the create_sensor() method.  You'll create a new "if" statement for your sensor.  If your driver is written in python then copy-paste an example that uses the  SensorDriverThread class, such as the test_sensor_python.   If your driver is written in another language, then copy-paste an example that uses the SensorDriverProcess class, such as the kinectv2_msdk.  Compared to the other steps this should be pretty straightforward.  

At this point you're finished and you should be able to use the "Add Sensor" button on the GUI to test your sensor.

## Other Considerations
If you're not an administrator on the project, then please create a new Pull-Request on github that includes your new sensor driver so others can use it too.

In order to keep the documentation up-to-date you should also update the Sensor List wiki page.

The Python SensorBase class uses some additional classes to talk to the SensorController, since those classes are also useful for the rest of the program.  The C\# SensorBase class, however, is stand-alone and implements this extra functionality directly in the base class.  For that reason, it is NOT advisable to try to port the Python SensorBase class, but rather one written in another language, such as the C\# version.  

Use the SendText() method to print stuff out to the Message Center on the Sensor Viewer page on the GUI. 
