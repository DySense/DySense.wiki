This page describes the contents of the sensor_metadata.yaml file located at dysense/metadata/.  Users won't need to change this file unless they're editing a sensor driver, or creating a driver for a new type of sensor.  Since it's a markup (YAML) file you have to be careful about correct spacing and punctuation. 

The metadata contains several different parts:

**driver name** - unique name for the sensor driver (e.g. test_sensor_python).  Uses all lowercase with underscores.

**version** - Version of the sensor metadata.  Should start at 1.0. If something is added to the metadata, but it's still compatible with old versions, then increment the minor version (e.g. 1.1).  If something is edited or removed, and is a breaking change, then increment the major version (e.g. 2.0)

**type** - unique identifier for each type of sensor.  Each sensor has a unique ID that is type + tag.  The tag is usually the serial number, so the type helps to avoid issues if two serial numbers are the same between different brands of sensors.  So ideally each brand would have it's own type, but that's not the case for legacy reasons.  If adding a new sensor then look through the following types to see if one matches your sensor, if not then create a new (unique) one that's 4 or less letters in all caps and add it to this list.

 * _TEST_ - drivers used to test DySense by creating fake data - not actual sensors
 * _KIN_ - kinect 
 * _IRT_ - infrared temperature
 * _GSK_ - greenseeker
 * _GNSS_ - global navigation satellite system receiver (i.e. GPS)
 * _CAM_ - camera
 * _LAS_ - lidar
 * _USC_ - ultrasonic (i.e. sonar)
 * _TRMB_ - driver using special Trimble NMEA messages.
 * _IMUB_ - inertial measurement unit plus battery measurement

**tags** - list of special identifiers that mark this sensor as have one or more special characteristics.  The following tags are supported.
  * _time_ - means the sensor can be used as a UTC time source
  * _position_ - means the sensor can be used as a position source
 
There are also different tags that can be applied to sensor settings or output data.  This is described more below.

**settings** - this is a list of settings that the user can specify and will be sent to the sensor driver when it is first created.   Each setting element can have the following properties:
 * _name_ (required) - unique setting name
 * _type_ (required) - data type of setting (float, string, int, bool)
 * _description_ (optional) - provide information about what setting means and any special values
 * _units_ (optional) - units of setting (e.g. Hz or seconds)
 * _default_value_ (optional) - value that will be populated when sensor is first added
 * _min_value_ (optional) - smallest allowed value
 * _max_value_ (optional) - largest allowed value
 * _tags_ (optional) - list of identifiers.  Right now the only supported tag is _changeable_ which indicates that the setting can be changed after the driver is already running.  This then must be supported by the sensor driver.  See test_sensor_python for an example of how to do this.

**data** - list of the pieces of data that the sensor driver returns to the rest of the program.  The order is important because it must match the order that the sensor returns the data in.   It's important to know that UTC time and system time are the first two pieces of data passed back for every single sensor. This is a standard, and so those 2 pieces of data should not be listed here.
 * _name_, _type_, _description_, _units_ - same as **settings** elements.
 * _decimal_places_ - for floating point numbers, this represents how many decimal places are significant. 
 * _tags_ - similar to sensor tags, this is a list giving special meaning to the piece of data.  The supported tags are
      * _position_x_ (or y or z) - must be specified if the _position_ tag is used on the sensor.  These must correspond to latitude, longitude, and altitude.  The are named generically (x, y, z) because program used to support more than LLA, but not anymore.
      * _roll_, _pitch_, _yaw_ - means the piece of data can be used to measure the Euler angle of the platform.
      * _height_ - means the piece of data can be used to measure the height of the platform above the ground.  This applies to distance sensors.  

**special_commands** - list of commands that can be sent to sensor driver, that are specific to this type of driver.
