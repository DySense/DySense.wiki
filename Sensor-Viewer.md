The Sensor Viewer is used to interact with individual sensors.  To access the Sensor Viewer, click on a sensor name in the sensor list on the left hand side of the GUI.   Each part of the screen is split up into different labeled boxes which correspond to each of the sections below.  

## Current Status

Quick overview of the current status of the sensor driver.  

 * **Health** - either Bad, Neutral, or Good.  The health is determined based on the current driver state, and it determines the color of the icon next to the sensor name in the list. 

 * **State** - the current state of the driver.  Examples of common states are:
    * _closed_ - the driver program is not currently running.  
    * _waiting_for_time_ - the driver is waiting for a UTC time stamp from the official Time Source sensor.
    * _normal_ - the sensor is receiving data, and the data is fine. 
    * _timed_out_ - the sensor is not currently receiving data or is not receiving data at the expected rate.  
    * _error_ - the driver could not successfully process the data it received.  For example it might have an invalid checksum.
    * _bad_data_quality_ - the driver successfully processed the data, but there is something in the data that indicates the data shouldn't be used.  For a GPS sensor this could mean there aren't enough satellites currently being tracked.

* **Saving** - whether or not the sensor data will be logged to a file _if a session is active_.   

## Common Settings

Settings that every sensor has in common.  These fields directly correspond with the information that is entered when the sensor is first added.  The 'Tag' field can be edited, but the sensor name and type cannot.  

## Settings

Settings that are specific to the type of the sensor.   If the window size is too small you may need to scroll down to see the additional settings.   Some of these settings, especially the ones that deal with monitoring the data (e.g. GPS fix type), are optional.

## Position / Orientation Offsets

These are important to set correctly.   If you haven't read the Coordinate Frames wiki page yet, then do so now.    

**Position Offsets** - these are measured in the "Sensor Offset Coordinate Frame".  This means you need to pick a convenient reference location on the platform that corresponds to (0,0,0), and then measure the distance between this spot and the selected sensor's origin.   The same reference (0,0,0) location must be the same one used for every sensor.   For example if you choose the platform origin as a GPS antenna, which is common, then the corresponding GPS sensor would have a position offset of all zeros.

**Orientation Offsets** - these are standard roll-pitch-yaw angles measured relative to the platform.  All three of these angles can be left as zero for simple sensors that point straight at the ground.  For sensors such as cameras, the yaw offset may need to be changed to either +90 or -90 depending on how the sensor is mounted.  See the Orientation wiki page for more details on determining the sign and magnitude of these offsets.

## Message Center

Two types of messages show up here.

**Stateful Messages** - updates about the state of the driver as far as the rest of the program is concerned.  Examples are "Driver Setup" or "Driver Timed Out".

**Driver Messages** - these are messages sent directly by the driver.  For a GPS driver this could be reporting the current fix.

## Data

Live view of the most recent data reported by the sensor.   Note that if a sensor has "bad_data_quality" then the data will still show up here, but it will not be used/saved by the rest of the program.  If the window size is too small to see all the data, then use the "Sensor Data" button on the Main Menu to see all sensor data at once in a grid view.  

## Commands

Generic commands that can be sent to any type of sensor.   Setup/Close refer to creating or shutting down the sensor driver program, while Start/Pause refer to the Saving state of the sensor.  

## Special Commands

Commands that are specific to the type of sensor.   If a sensor driver doesn't accept any special commands, then this box will not show up on the Sensor Viewer.  
