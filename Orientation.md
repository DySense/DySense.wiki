Orientation allows us to describe how one body (or coordinate frame) is oriented relative to another frame.  If you haven't read the Coordinate Frame wiki page yet then do that now.   There are many different ways to describe orientation, but in DySense the only description that's a good fit is Euler angles which are explained more below.

# Why do we care about orientation?

If we know the XYZ coordinates of a sensor, that's only half the story.  To fully describe how a sensor is positioned in the world we need to describe both its location and orientation.   For some applications where accuracy isn't critical and sensors are always pointed straight at the ground and facing forward, then orientation may not be useful. 

Below are some applications where you would care about knowing the orientation of a sensor

 - If your platform isn't stable (it can tilt or lean) then you can have noticeable errors in sensor position.  In addition knowing the orientation would allow you to filter out measurements when the sensor isn't pointed towards the ground. 
 - If you ever need to find the position of an item within a single image, or build an accurate point cloud from kinect depth images, then it's important to know the orientation of the sensor.  
 - For photogrammetry, knowing camera orientations can improve image-pairing by making the process faster and make it more likely to find matches when there aren't many features in common. 

If you don't care about orientation that's perfectly fine! Orientation is optional in DySense.  If the orientation of the platform or sensor isn't measured then it's stored as "not a number" NaN.

# Representing Orientation

In DySense, orientation is represented as Euler angles, which is a sequence of 3 rotations.   It's much easier to visualize this, which wikipedia already does really well, so check out the link.

https://en.wikipedia.org/wiki/Euler_angles#Relationship_with_physical_motions

Unfortunately with Euler angles there are a lot of different representations depending on which axes you rotate about.  There's a standard which is used in aviation and that's 

 - First rotate about the Z axis
 - Then rotate about the new Y axis 
 - Finally rotate about the new X axis

Notice the word *new*.  Each time you rotate the frame you change the other two axes, and those new axes are what you rotate around next.  

Each time you rotate you do so by a certain angle.  So 3 rotations = 3 Euler angles.   The z-y'-x'' sequence above usually refers to these angles as yaw, pitch and roll.   These are the names that DySense uses, but they are typically listed as (roll, pitch, yaw).    These angles are always stored in degrees.   Yaw is sometimes referred to as heading.

As an example we may want to represent to the orientation of our platform frame with respect to the world North-East-Down frame.   To understand what this means we first align the two frames so Forward=North, Right=East and Down=Down.   This is the orientation where all 3 angles are zero.  So 0 yaw is when facing north and 0 roll and 0 pitch is when the platform is parallel to the earth which makes sense.   

Then we first yaw about the down axis, then pitch about the new "right" (y) axis, then finally roll about the new "forward" (x) axis.  

An very important thing to know is what defines a positive rotation versus a negative rotation.   It's easy to remember using the right-hand rule shown in the figure below.   Using your right hand simply point your thumb in the direction of the axis you're rotating around and the direction the rest of your 4 fingers curl in is a positive rotation.

[[images/right_hand_rule.png]] 

So if you want to think about your platform as an airplane, even if it's not, then 
 - positive yaw = turning to the right (clockwise) when looking from the top downwards
 - positive pitch = nose lifting upwards
 - positive roll = left wing raising upwards

[[images/roll_pitch_yaw_small.png]]

# Measuring Orientation

There are different ways to measure the orientation of your platform with respect to the world.   If you also manually define the orientation of each sensor with respect to the platform (which is fixed) then DySense can calculate the orientation of your sensors with respect to the world, which is what you really want.  

To measure roll and pitch you typically use a sensor with a gyro or a rate gyro + accelerometer.  These sensors are commonly called an inertial measurement unit (IMU).  An example of an IMU is the UM7 orientation sensor
https://www.pololu.com/product/2741

These IMU's sometimes contain electronic compasses, also known as magnetometers, which allow you to measure yaw.   However these can be hard to calibrate and don't work well around metal since it uses the earth's magnetic field.

Another solution for determining yaw, which is much more expensive, is to use real-time kinematic GPS with  2 antennas which is shown on the Coordinate Systems wiki page.  These two antennas can either be attached to the same receiver, such as the BX982, or be attached to two separate receivers.  In the latter case the yaw is "derived" in post-processing using the latitude and longitude of each individual receiver.

At the time this was written DySense only supports an IMU by New Earth Robotics which is no longer available.

# Problems with Euler Angles

There are multiple sets of (roll, pitch, yaw) angles that correspond to the exact same orientation.  To eliminate this ambiguity DySense limits the angles to these ranges when processing data.  
   - Roll between +/- 180 degrees
   - Pitch between +/- 90 degrees
   - Yaw between +/- 180 degrees

When you pitch +/- 90 degrees there is a singularity commonly called "gimbal lock" where the X and Z axes become aligned and you lose a degree of freedom.   This would correspond to a camera looking straight ahead (+90 pitch) or straight backwards (-90 pitch).   While nothing "breaks" when this happens you can get very large changes in Euler angles that correspond to very small changes in orientation.  For example the angles (90, 89, 90) and (0, 90, 0) are only 1 degree apart.   As a way to conceptually understand this imagine flying over the north pole of the Earth, your longitude will change very rapidly even though you didn't fly very far.  

As mentioned above there a lot of different representations depending on a lot of different things.   In a perfect world roll, pitch and yaw would only refer to the rotation sequence defined above, however some applications will re-use this terminology with different sequences, so when you're using orientation it's sometimes a good idea to convert the angles into an unambiguous form, such as a rotation matrix or quaternion.  

If you're interested in learning more about Euler angles this is a great reference
http://danceswithcode.net/engineeringnotes/rotations_in_3d/rotations_in_3d_part1.html
