This page lists which sensor types are supported right now, in alphabetical order.  Each type has a brief description and anything you need to be aware of to use the sensor.  If you would like to use a sensor that's not listed, please see the Developing New Driver wiki page.  
 
### Canon EDSDK
Supports the Canon EOS line of cameras.  Rather than saving the images to a SD/CF card, the images are downloaded from the camera and automatically renamed.  This driver was developed using both the Canon 7D and Rebel t5i cameras.  The camera is intended to operate in Manual mode, but it appears to also work in other modes.  

This driver is written in C\# using the .NET framework so it can only be used on a Windows computer.  The actual SDK isn't publicly released by Canon, so you must request it from their website.  Once you have it, simply copy the contents of /EDSDK/EDSDK/Dll to /DySense/sensors/camera/canon_edsdk/

To setup the camera, first power it on in Manual mode and connect it to the computer over USB.  Once you click _setup_ on the DySense GUI the sensor driver should automatically detect the camera and display in the Message Center something like "Not connecting to camera because serial number (19741891) doesn't match driver."   Next copy the number in parenthesis (i.e. 19741891) to the clipboard, close the driver, and paste the number in the _Serial Number_ setting box.   Once you setup the driver again you should see "Found matching serial number. Camera connected." which means the computer can now talk to the camera.   Definitely save this updated driver with a configuration file so you don't have to repeat this step every time you want to collect data.
 
The serial number is used so that DySense can associate the sensor driver with the camera, so if you have more than 1 camera plugged into the computer it will correctly detect the right cameras.  

Note that the phrase "serial number" is used to describe this camera ID, but this is NOT correct.  It's actually the internal body ID of the camera, which is sometimes the serial number and sometimes not.   Some cameras will report a negative number such as -1419412, this is fine, it will still work.

Even though you can use more than 1 camera at a time, they must never save images to the same directory at the same time. 

Be aware that using the flash on the camera may cause additional latency since the camera will delay taking the image.  Also using the flash isn't tested.  You should not change the capture latency unless you know what you're doing.  

The fastest triggering rate depends on the camera model, but for the ones listed above it's between 0.6 and 0.7 seconds per image.  If you want to trigger as fast as possible set the trigger period to 0.5 seconds.   If the driver source code seems overly complicated, that's because sometimes the camera returns images out of order when trigger quickly, so it contains extra logic to deal with this.  

There's an option for running a battery check when the sensor driver first starts up. If the camera is low on battery you will receive an error.  

### GPS NMEA

Processes standard GGA messages from a GPS receiver.  This is a standard NMEA message and should be supported by almost all GPS receivers.  There are different drivers for this.  A "serial" driver that reads message from the serial port, and a "test" driver that reads the message from a text file.  

The GGA message can optionally be used to monitor the number of satellites and current fix type.   To monitor the type of fix enter the correct number below

 1. Standard GPS Fix
 2. Differential Fix (DGPS)
 3. Precise Positioning System (PPS)
 4. Fixed Real-Time Kinematic (RTK)
 5. Float/Location RTK or OmniSTAR

It will also show the corresponding number in the Message Center once started up.  For example "Current fix: DGPS (2)".

If you're using RTK you want a Fixed RTK (4), not a Float solution (5)

If you optionally want to monitor the _Required Error_ then you must also set the GPS receiver to output GST messages.   Otherwise you will see an error message like "Received 100 GGA messages without receiving a GST message" since the driver is waiting on a GST message to monitor the error.

### GPS TRMB

This is very similar to the NMEA version, except that it uses both GGK and AVR messages to determine position and orientation.  This is available on multi-antenna receivers.  These are still NMEA messages, but they're not standard messages, they're special Trimble messages.   

Since they are different messages they have different numbers for monitoring the current fix:

 1. Autonomous GPS (same as standard)
 * RTK Float
 * RTK Fix (this is usually the one you want if you're using RTK)
 * DGPS, code phase only
 * SBAS (WAAS/EGNOS/MSAS)
 * RTK float 3D Network
 * RTK fixed 3D Network
 * RTK float 2D Network
 * RTK fixed 2D Network
 * OmniSTAR HP/XP solution
 * OmniSTAR VBS solution
 * Location RTK solution
 * Beacon DGPS

### Greenseeker

Design to work with the Trimble Greenseeker crop sensing sensor.  It has not been used with the hand-held version, although that may work.  

### IMU NER

An inertial measurement unit sensor (IMU) from New Earth Robotics (NER).   This sensor is no longer available   

### IRT UE

Infrared temperature (IRT) sensor from Micro Epsilon (UE).  This was developed using the ThermoMETER CT-SF02-C1 with a Serial to USB FTDI 3.3V DEV-09873 device on the output.  

### Kinect v2 MSDK

Driver for version 2 of the Kinect.  Since this driver uses the Microsoft SDK it will only run on a Windows computer.  At the very least this requires a dedicated USB 3.0 port, but there are other considerations to bandwidth that can lead computers to not be able to process the full 30Hz output of the Kinect.   If you're having other problems you should download and run the Kinect Configuration Verifier Tool and make sure you can get consistent frame rates.   One computer that is known to work with the Kinect is the surface pro 2 (or newer).   Unfortunately, since the surface pro's only have 1 USB port you may not be able to use other sensors at the same time since the kinect requires so much bandwidth.   

### Lidar Lite

This driver was written for the original LidarLite by PulsedLight3D, which was connected to a microcontroller using I2C.  That product is no longer available as Garmin bought them, and is now offering a LidarLite version 3.  

### Sonar Banner QE

This sensor is for a Sonar QE sensor from Banner Engineering, attached to a microcontroller which has an ADC to send the data over a serial port to the computer.   

### Test Sensor Python

This is not a real sensor, but rather is a driver that produces fake data, mostly random numbers, for testing DySense.

### Test Sensor CSharp

Same concept as the test sensor in Python, but sensor has not been updated recently and will not work.
