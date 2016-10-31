The post-processing section of DySense involves geo-tagging each sensor measurement based on its timestamp, as well as optionally uploading the results to a Database.   Currently, post-processing is implemented in a script that can be called from the command line.   The following steps show how to process an output session:

1. Open a command shell at the following path 
     * DySense/dysense/processing/
2. Run the script called 'processing.py' and pass it the path the directory you want to process.  For example
     * python processing.py "path_to_session"

If it doesn't already exist, the processing.py script will create a new directory called 'processing/' inside the session directory.  The actual results will be stored in a time-stamped directory.   For example

"path_to_session"/processing/processed_20160919_172435/

If you look in this directory you will find a 'tagged_logs/' directory that contains a data log for every sensor with its corresponding position, orientation, and height above ground.   If a sensor measurement didn't have a corresponding GPS measurement to determine its position, then the measurement will not be included in this post-processed data log.  

There is also a platform state log, for example "platform_state_20160919_134426.csv", that contains the position, orientation and height above ground of the origin of the platform coordinate frame (see the Coordinate Systems wiki page).
