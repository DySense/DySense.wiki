Sources refer to the individual sensors that are used to provide 'standard' information to the rest of the program.   Currently, there are four types of data sources: time, position, orientation, and height above ground.   To change which sensors are selected for these different sources use the "Selected Sources" button on the Main Menu of the DySense GUI.   The 'tags' property in the 'sensor_metadata.yaml' file lists which types of sensors can be used for different sources.  

# Time Source

There has to be exactly one source that provides a UTC time stamp to the rest of the program.  This is typically a GPS sensor.

# Position Sources

There must be one or more GPS sensors that are fixed to the platform that can provide a latitude / longitude measurement.  The average of the position sources is used as the origin of the platform coordinate frame (see the Coordinate Frames wiki).

# Orientation Sources 

There are three angles that can be independently selected.   All three of these are optional, and if set as N/A (not available) then the angle (e.g. roll) will be assumed to be 0 when calculating sensor positions.  Also, these angles will show up as NaN (not a number) when geo-tagging sensors.  If multiple sensors are used to measure these angles then care must be taken to avoid the Euler singularity described in the Orientation wiki page.  

# Height Sources

The optional height sources are used to measure how high origin of the platform frame is above the ground.  If there are multiple height sensors then the default is to average the measurements during post-processing.   If no distance sensors are available for measuring height above ground then a fixed value can be entered.  This value should be the height of platform frame (i.e. the height of the GPS antenna).  If a fixed height is entered and a height sensor is selected then the fixed height is only used when there is no height measurement corresponding to a certain time range.  
