[[https://github.com/DySense/DySense/blob/master/dysense/resources/horizontal_logo.png|alt=dysense_logo]]

#What Is DySense?
The Dynamic Sensing Program (DySense) is a free, open-source data collection program that provides the means to obtain, organize and geo-locate sensor data. 

Existing in-house data collection programs are typically setup for a certain set of sensors, and it can be time consuming to add/remove sensors as requirements change.  In addition, these programs tend to be closed-source or depend on commercial licenses which discourages integration between various groups.  DySense was designed to address these shortcomings (among many others) and is becoming the new standard for collecting data across multiple platforms such as ground vehicles, UAVs and static sensor nodes.

###Main Features
 * *Cross Platform* - runs on Windows, Mac or Linux
 * *Extendable* - able to support sensor drivers in any major programming language
 * *Live Monitoring* - allows user to view live sensor data and can automatically notify user of any issues
 * *Configurable* - supports many common setups (e.g. one GPS, multiple GPS, surveyed position, etc)
 * *Dynamic* - sensors can be easily added/removed as the program is running, and it's possible to add new types of sensors without manually changing the user-interface.
 * *Accurate* - uses the computer clock along with a UTC time source to more precisely time-stamp data samples and can also account for variations in sensor orientation (roll, pitch, yaw)
 * *Distributed* - allows users to remotely interact with sensors or combine multiple computers for more processing power, bandwidth, etc [this feature is still under development]
 * *Lightweight* - can run on a single board computer (SBC) which could be equipped on a UAV or a statically placed out in a field
 * *Scientific* - records extra information ranging from operator name to the units on individual sensor measurements
 * *Community Based* - growing collection of well tested sensor drivers 

#DySense Basics

At its core DySense is split into two concepts, sensor drivers and a sensor controller.  The program organizes all of the data it collects into 'sessions'.    

##Sensor Drivers
Every type of sensor has a corresponding 'driver' which is either a file or a separate program that's in charge of interacting with the physical sensor hardware and getting the sensor data back to the rest of the program.

Sensor Drivers typically use lower level Device Drivers (like for a serial port) or sometimes require Software Development Kits (SDKs) to interact with the sensor hardware.

##Sensor Controller
The Sensor Controller is in charge of all interactions with the Sensor Drivers. For example starting each driver, monitoring driver status, etc.  There's typically only one Controller for each computer that has sensors hooked up to it.  

##Session
A session is a continuous period of collecting data from one or more sensors.  When the user starts a new session DySense creates a new 'session folder' that contains all the files associated with session.  Those files included sensor logs, sensor data files, session metadata, etc.  A description of the output folder structure is discussed in the DySense Output wiki page.

#Getting Started With DySense?
Please see the 'Getting Started' wiki page for details on using DySense for the first time.

#Project History
DySense was started in early 2016 within the Poland Lab for Wheat Genetics by Kyle McGahee and Ethan Wells.  



