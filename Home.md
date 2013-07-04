Documentation for dp.kinect is available below, in the descriptive information readily available in the Max inspector for dp.kinect, or implied with the usage examples in the included demo patcher.

dp.kinect within the Beta period has a limited lifespan; typically 4 weeks from the release date. The intention is to encourage frequent updating and feedback during the Beta period.

The output of the external should be equivalent to jit.openni. The attributes have changed from jit.openni. This is intentional. You will often find an equivalent attribute. Any differences or issues not disclosed below may be known or unknown. I request you look at the closed and issues at  https://github.com/diablodale/dp.kinect/issues and open a new issue as needed.

##dp.kinect Setup#
* Windows 7 or Windows 8
* Cycling74 Max/MSP/Jitter 6.x or newer. Max 5.1.9 has only been casually tested http://cycling74.com/downloads/
* Microsoft Kinect Runtime or SDK v1.5 or newer  http://www.microsoft.com/en-us/kinectforwindows/develop/developer-downloads.aspx
* dp.kinect itself from http://hidale.com/dp-kinect/#download
* When you create a dp.kinect object in Max, it is possible you receive an error message saying you are missing the Microsoft Visual C++ 2010 Runtime. If you do receive this error, easily download the needed package at http://www.microsoft.com/en-us/download/details.aspx?id=5555

dp.kinect icensing terms are available at http://hidale.com/dp-kinect/. Microsoft enforces some of their licensing terms via Kinect hardware/software which exposes different functionality. Part of the topic is discussed at http://msdn.microsoft.com/en-us/library/hh855358.aspx

**Caution:** Installing the official Microsoft Kinect runtime/drivers and the SensorKinect driver for OpenNI v1.x is not supported.

##Major Features#
* **_Beta v0.8 was just released!_** The documentation for the new features is still being written. Until it is complete, explore the new demo patcher and the descriptions in the inspector.
* Image and depth sensor output in several formats, sizes, extended ranges, etc.
* User/player identification as related to the depth sensor output (playermap)
* User events (e.g. user seen, user lost, etc.)
* Skeleton joints with orientations, center of mass, floor with all in meters or mm
* User events, center of mass, and skeleton joints in an native OSC format or max route friendly format
* Near mode, IR emitter control supported on Kinect for Windows sensors
* Multiple Kinects supported simultaneously
* Attributes to filter data based on confidence in the data
* Smoothing of skeleton data is configurable
* Camera field of view values, alignment, synchronization of depth/image
* Accelerometer readings, tilt values, motor control
* Two levels of error messages to aid in debugging
* Output is very compatible with the output of jit.openni to aid in migration
* and more...

##Recent Changes##
v0.8.2 changed order of soundinfo data available on its attribute and message on bang output
v0.8.1 Enabled speech and soundsourceinfo to be used even when no visual data is being streamed.  
v0.8.0 Major feature update. Many features previously private are not public. Wiki documentation is in progress  
v0.7.0 attributes in the inspector are now categorized; general internal improvements  
v0.6.9 fix for Max 5.x compatibility issue found in v0.6.7  
v0.6.7 additional IR output number formats; fixed obscure YUV color bug; updates for Max SDK 6.1.1  
v0.6.6 internal updates and optimizations  
v0.6.5 fixed some backwards compatibility bugs  
v0.6.4 Added infrared output

##Known Issues or Limitations#
* joint orientation/rotation is different than in jit.openni and is discussed below
* The Kinect v1 hardware does not support simultaneous color and IR streams; the hardware is bandwidth limited

##Max message support#
`bang` the Kinect runtime to be queried for any updated data with optional waiting/blocking. After this, matrices, user events, user center of mass, and user skeletons are output from the outlets as configured using the dp.kinect configuration attributes.

`open` initializes and opens a connection to a Kinect. If only one Kinect is attached to the computer and no `@idkinect` has been set, then dp.kinect defaults to the only attached Kinect. Success/failure is reported at dumpout.

`read` supported primarily for compatibility with jit.openni. No XML file is read. Instead, the message is accepted and a result generated to allow for easier migration. Otherwise, its functionality is the same as `open`. Success/failure is reported at dumpout.

`close` closes the active connection to the currently open Kinect

`getusbidlist` returns a list of symbols representing unique USB id's for all Kinects attached to the computer on dumpout. This ID is not specific to a Kinect. Instead, it is specific to the USB connection to a Kinect. If you move a Kinect to a different USB port, you will get a different ID for that Kinect. If you swap identical Kinects on the same USB port, you will likely get the same ID. Be aware of this when you are planning and testing complex installations with multiple Kinects. You can use one of these symbols to set the `@idkinect` attribute of a given dp.kinect.

`pixeltoskel` Takes a series of three numbers representing a depth pixel (x coordinate, y coordinate, z depth value) from a depthmap and transforms it into a real world (skeleton space) x, y, z, coordinate.

This object also supports the normal compliment of Max/Jitter messages to set/query attributes, get a summary via dumpout, etc. Its dumpout output will follow standard conventions through use of standard Max/Jitter APIs.

##Attributes#
Attributes are [now on their own page](wiki/Attributes).

##User, Skeleton, Joints, Sound Info, and Speech Recognition Data#
All data of this nature is now [documented on its own page](wiki/User,-Skeleton,-Joint,-Sound-Info,-and-Speech-Recognition-Data).