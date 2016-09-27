Understanding the main coordinate frames used by DySense is an important part of being able to use the program effectively.   As a quick reminder every coordinate frame has an origin and a set of 3 axes, X Y and Z.   Typically coordinate frames are attached to different object (bodies) that you care about.  In DySense these objects are sensors, the platform and the world.   

#Platform Coordinate Frame

The platform frame is fixed to the platform holding the sensors. The positive axes directions are

 - X - Forward [out of the front of the platform]  
 - Y - Right [out of the right side of the platform]
 - Z - Down [at right angles to X and Y axes]

If a single GPS antenna is used then that antenna is the origin of the platform frame.   If the platform uses multiple GPS antennas then the origin of this frame is the average antenna location.  

The image below is a visual example of this coordinate frame.  The 2 antennas are shown in blue, the origin is shown as a black 'X', and the coordinate axes are shown in red.  

[[images/platform_frame_2_gps.png]]

This frame definition is almost always used for aerial vehicles which makes it possible to have consistent frames between ground and air platforms.  Also, typically what you care about measuring (e.g. plant data) is below the platform which is in the positive Z-direction which is nice.  

Note that the Z axis is usually, but not always, pointing at the ground.  For example if your platform is tipped over on its side then the Y axis may be pointing at the ground.  This is because the frame is fixed to the platform, not the world. 

For platforms that don't have a clear "front" such as gantries or static platforms, you must simply choose a front direction and stick to that convention.  
   
#Sensor Offset Coordinate Frame

This is the exact same as the platform frame (forward-right-down, fixed to platform), except that origin is chosen by the user.  All sensor offsets are measured in this frame.  For example in the image above, it's more convenient to pick one of the two antennas as the origin (0,0,0) and measure all sensors relative to that antenna, rather than the average antenna location which may just be a point in the air. 

#Sensor Coordinate Frame

The sensor coordinate frame is fixed to the body of the sensor.  Each sensor has its own frame with the positive axes defined as

 - X - Top of the sensor
 - Y - Out of right side of sensor 
 - Z - The direction of the sensor measurement

For simple sensors that only measure in one dimension, for example an infra-red temperature (IRT) sensor, there might not be a clear 'top' of the sensor.  In that case simply pick a top, mark it, and stick with it. 

However for sensors that measure in more than one dimension, for example cameras, it always matters and it should be clear what the 'top' of the sensor is.  The top of the sensor corresponds to the top of the image.  

The location of the origin is defined by the type of sensor  
  - distance sensors (sonar) - the origin is at the point where the distance would be zero
  - simple sensors (greenseeker) - the origin is at the point where the measurement starts from 
  - optical sensors (camera) - the origin is located at the image sensor

Examples of these 3 types of sensors are shown below.

[[images/sonar_frame.png]]
[[images/greenseeker_frame.png]]
[[images/camera_frame.png]]

This frame definition is chosen so that when sensors are attached to the platform in a normal way, that is facing forward and measuring something on the ground, the sensor XYZ axes and the platform XYZ axes are going in the same directions.  That is the "top" of the sensor is in the "forward" direction.

#World Coordinate Frame

The standard world frame used by DySense is Latitude, Longitude, Altitude (XYZ) defined relative to the WGS84 datum.   Latitude and longitude are always specified by degrees and altitude is the distance (in meters) above the ellipsoid, not above mean sea level.  

[[images/lat_lon.png]]

#Local Coordinate Frame

In some parts of the program, for example in the "map" displayed in the DySense GUI, it's useful to use a local coordinate system that's tangent to the earth.   

DySense uses the North-East-Down (XYZ) coordinate system shown in image below.   This is to stay consistent with the Z axis being positive downwards as it is in the platform frame. 

[[images/ned.jpg]]





