dp.kinect exposes the functionality of the Microsoft Kinect for Windows v1 sensor to the [Max](http://cycling74.com/) patching environment. Below you will find the system requirements, setup, and reference guide.

Strongly recommended sources of additional leaning and documentation include
* Max tutorials. This core knowledge on sending messages and manipulating Jitter matricies is essential. You can find the tutorials under the Help menu in Max.
* Microsoft [Kinect programming guide](http://msdn.microsoft.com/en-us/library/hh855348.aspx). This guide teaches you about the coordinate system for the Kinect, depth maps and their range, skeletal tracking, facial recognition, and much more.
* The demo patch included with dp.kinect. This demo patch demonstrates simple and quick usage of dp.kinect. You can also find advanced usage in the subpatch.

###Setup#
* Kinect for Windows v1 sensor
* Windows 7, Windows 8, Windows 8.1
* Install [Cycling74 Max 6.x (32 or 64-bit)](http://cycling74.com/downloads/) or newer. Max 5.1.9 has only been casually tested
* Install [Kinect for Windows Runtime v1.7 or higher](http://www.microsoft.com/en-us/download/details.aspx?id=36997). Older runtimes have been casually tested and should function with some features being unavailable on older versions (e.g. 1.5.2 does not support extended depth data).
* Download dp.kinect from http://hidale.com/dp-kinect/#download. Open the ZIP archive.
* Place all files from the distribution archive into a common directory.
* FaceTrackData.dll is optional and only needed if you want to enable the facetracking feature. You can download this DLL separately from http://hidale.com/dp-kinect/#download.
* Register dp.kinect by clicking the register button in the demo patch and choosing the dpkinect.dpreg registration key distributed with the archive. This grants you a 14-day trial license. After this trial, you will need to [purchase a license](http://hidale.com/dp-kinect/) to continue using dp.kinect.
* When you create a dp.kinect object in Max, it is possible you receive an error message saying you are missing the Microsoft Visual C++ 2012 Runtime. If you do receive this error, easily download and install the needed package from http://www.microsoft.com/en-us/download/details.aspx?id=30679

dp.kinect licensing terms are available at http://hidale.com/dp-kinect/. Microsoft enforces some of their licensing terms via Kinect hardware/software which exposes different functionality. Part of the topic is discussed at http://msdn.microsoft.com/en-us/library/hh855358.aspx

**Caution:** Installing the official Microsoft Kinect runtime/drivers and the SensorKinect driver for OpenNI v1.x is not supported.

###Major Features#
* Image and depth sensor output in several formats, sizes, extended ranges, etc.
* User/player identification, location, and occlusion
* Skeleton joint tracking with orientations
* Face tracking
* Speech recognition and sound position location
* Data available in native Max route format or OSC
* Multiple Kinects supported simultaneously
* Near mode, seated mode, IR emitter, and color camera control supported on Kinect for Windows sensors
* Data filtering, smoothing, rotation to gravity, synchronization
* Accelerometer readings and tilt motor control
* Two levels of error messages to aid in debugging
* Output is very compatible with the output of jit.openni to aid in migration

###Recent Changes#
v0.93 Internal changes  
v0.92 added irgamma feature; allowing control of a gamma function for the IR image  
v0.91 Joint 32 and 64-bit release, improved YUV quality, multiple Kinect joints data buffering fix  
v0.90 Yet more error handling for sudden unplug of Kinect, more 64-bit porting  
v0.89 First public release with 64-bit support  
v0.88 Internal changes  
v0.87 Added automated registration and unregistration. Good for automated installation/setup  
v0.86 Detailed color camera control on Kinect for Windows sensors, new registration mechanism  
v0.85 new face tracking feature; better scaling across multiple CPU cores for all features by using multiple worker threads

###Compatibility with jit.openni##
The output of the external is compatible with jit.openni yet faster, more stable, and more accurate. The attributes to control options have changed from jit.openni. This is intentional. You will often find an equivalent attribute.

###Known Issues or Limitations#
* The Kinect v1 hardware does not support simultaneous color and IR streams; the hardware is bandwidth limited
* Optional joint orientation data is different than in jit.openni
* If you experience bugs or failures with dp.kinect, please research past issues at  https://github.com/diablodale/dp.kinect/issues. If you still do not find a solution to your issue, please open a new issue.

###Messages Supported#
`bang` Causes the Kinect to be queried for any updated data with optional waiting/blocking. After this, matrices and message-based data are output from the outlets as configured using the [attributes](wiki/Attributes).

`open` Initializes and opens a connection to a specific Kinect. If only one Kinect is attached to the computer and no `@idkinect` has been set, then dp.kinect defaults to the only attached Kinect. Success/failure is reported at dumpout.

`read` Is supported primarily for compatibility with jit.openni. No XML file is read. Instead, the message is accepted and a result generated to allow for easier migration. Otherwise, its functionality is the same as `open`.

`close` Closes the connection to the currently open Kinect

`getusbidlist` Returns a list of symbols representing unique USB ID's for all Kinects attached to the computer on dumpout. This ID is not specific to a Kinect. Instead, it is specific to the USB connection to a Kinect. If you move a Kinect to a different USB port, you will get a different ID for that Kinect. If you swap identical Kinects on the same USB port, you will likely get the same ID. Be aware of this when you are planning and testing complex installations with multiple Kinects. Use one of these symbols to set the `@idkinect` attribute of a given dp.kinect. Below is an example when two Kinects are connected to the computer.

    getusbidlist      <-- sent to the inlet
    usbidlist USB\VID_0409&PID_005A\5&332C30EE&0&1 USB\VID_0409&PID_005A\6&355ABBF1&0&2      <-- received from the dumpout outlet

`pixeltoskel` Takes a series of three numbers representing a depth pixel (x column, y row, z depth value) from a depthmap and transforms it into a real world (skeleton space) x, y, z coordinates. The behavior of this message is affected by the values of `@distmeter` and `@flipx`. An example:

    pixeltoskel 110 85 2.4    <-- sent to the inlet
    pixeltoskel -0.42012 0.294084 2.4    <-- received from the outlet

`resetcolor` Resets all the color camera image settings to their defaults.

This object also supports the normal compliment of Max/Jitter messages to set/query attributes, get a summary via dumpout, etc. Its dumpout output will follow standard conventions through use of standard Max/Jitter APIs.

###Special Dumpout Messages#
Some messages are automatically generated and output simultaneously from the dumpout outlets of all dp.kinects created in Max.

`newkinect` Indicates that a new Kinect was plugged into the computer. It will be followed by two symbols. The first symbol is the USB ID for the new Kinect plugged in. The second symbol is a pseudo-unique identifier for the Kinect hardware and should not be used. This is an example message received after a Kinect was plugged into a computer:

    newkinect USB\VID_0409&PID_005A\5&332C30EE&0&1 USB\VID_045E&PID_02AE\A00363A06509053A

`lostkinect` Indicates that a Kinect was unplugged, lost, or unable to fully initialize. It will be followed by a symbol representing the USB ID for the Kinect in question. You will often have an error message in your Max window providing further details. This is an example message received after a Kinect was unplugged from a computer.

    lostkinect USB\VID_0409&PID_005A\5&332C30EE&0&2 


###Attributes#
Attributes are now [documented on their own page](wiki/Attributes).

###Depth, Color, IR, Playermap, Point Cloud#
Depthmap, color image, infrared image, playermap, and point cloud data (all matrix-based) are now [documented on their own page](wiki/Matrix-Based-Data).

###Skeleton Position, Joints, Face tracking, Sound Info, Speech Recognition, and Other Data#
User position, skeleton joints, face tracking, sound information, speech recognition, floor identification, and all other message-based data of this nature are now [documented on their own page](wiki/Message-based-Data).