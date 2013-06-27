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
* **_Beta v0.8.0 was just released!_** The documentation for the new features is still being written. Until it is complete, explore the new demo patcher and the descriptions in the inspector.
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
`bang:` the Kinect runtime to be queried for any updated data with optional waiting/blocking. After this, matrices, user events, user center of mass, and user skeletons are output from the outlets as configured using the dp.kinect configuration attributes.

`getusbidlist:` returns a list of symbols representing unique USB id's for all Kinects attached to the computer on dumpout. This ID is not specific to a Kinect. Instead, it is specific to the USB connection to a Kinect. If you move a Kinect to a different USB port, you will get a different ID for that Kinect. If you swap identical Kinects on the same USB port, you will likely get the same ID. Be aware of this when you are planning and testing complex installations with multiple Kinects. You can use one of these symbols to set the `@idkinect` attribute of a given dp.kinect.

`open:` initializes and opens a connection to a Kinect. If only one Kinect is attached to the computer and no `@idkinect` has been set, then dp.kinect defaults to the only attached Kinect. Success/failure is reported at dumpout.

`read:` supported for compatibility with jit.openni. No XML file is read. Instead, the message is accepted and a result generated to allow for easier migration. Otherwise, its functionality is the same as `open`. Success/failure is reported at dumpout.

`close:` closes the active connection to the currently open Kinect

This object also supports the normal compliment of Max/Jitter messages to set/query attributes, get a summary via dumpout, etc. Its dumpout output will follow standard conventions through use of standard Max/Jitter APIs.

##Attributes#
`distmeter:` distance measured in meters (millimeters = false)

`waittime:` wait time in ms for frames of data from the Kinect runttime

`elevation:` get/set the elevation of the Kinect; there are range and time limits imposed by design

`flipx:` flip/negate the X axis for all data

`floor:` list of 6 floats representing the floor clipping plane. Its values are affected by `@flip` and `@distmeter`. For compatibility with jit.openni, the first 3 are the X, Y, Z coordinates for a point on the plane and the second 3 are the I, J, K of a normal vector. These will be the same values as are output with the floor OSC message. Natively, the Kinect SDK describes the clipping plane as an equation. Given the floor output of 6 floats, you can derive the native SDK values:

    Ax + By + Cz + D = 0
    A = I value; negate if @flipx=1  
    B = J value  
    C = K value  
    D = -Y value; in meters or mm by @distmeter

`smoothing:` 5 floats representing your smoothing configuration, see detail at http://msdn.microsoft.com/en-us/library/jj131024

`skeleton:` choice of skeleton output where 0=off, 1=joints, 2=joints + orientation

`flooronbang:` cause the `@floor` values to be output via OSC on each bang

`colormap:` choice of colormap to be output on the 2nd outlet where 0=off, 1=RGB, 2=RGB from YUV, 3=YUV

`colormapres:` choice of resolution for colormap where 0=80x60, 1=320x240, 2=640x480, 3=1280x960. Not all resolutions are supported given Kinect hardware and colormap format.

`depthmap:` choice of depthmap to be output on the 1st outlet where 0=off, 1=depth, 2=depth + player index

`depthmapres:` choice of resolution for depthmap where 0=80x60, 1=320x240, 2=640x480. Not all resolutions are supported given Kinect hardware.

`type:` choice for number format of depthmap matrix (long, float32, or float64)

`depthonlyplayers:` filter the depthmap given identified players. Requires `@depthmap=2`

`depthfov, colorfov:` depth or color camera field of view as a list of three floats: horizontal vertical diagonal

`depthfocal, colorfocal:` depth or color camera focal length in pixels

`irmap:` choice of infrared (ir) data to be output on the 3rd outlet where 0=off, 1=on

`irmapres:` choice of resolution for ir matrix where 0=80x60, 1=320x240, 2=640x480. Not all resolutions are supported given Kinect hardware.

`irtype:` choice for number format of infrared (ir) matrix output (char, long, float32, or float64). Choosing char results in a loss of precision.

`playermap:` choice of playermap to be output on the 4th outlet

`nearmode:` choice of enabling the Kinect's near mode support. Not all hardware supports this mode.

`depthrange:` choice of 3 depth ranges: 0=standard, 1=overflow values, 2=extended/no limit

`skeletonformat:` choice for the format of messages on the 5th outlet where 0=OSC, 1=max route friendly

`posconfidence:` position confidence must be this value or higher. There are only three possible confidence values [0.0, 0.5, 1.0] from the Kinect. Therefore setting this attribute to 0.4 will generate the same results as setting it to 0.5.

`verbose:` enables verbose error messages to be output in the Max window to aid in debugging

`idkinect:` set this to be the USB id for the Kinect associated with the dp.kinect. You can retrieve a list of possible ids using the message `getusbidlist`

`unique:` limit output of depth, color, ir, or playermap matricies where 0=always out a matrix on a bang, 1=only output unique matricies. If you set this value to be 1, it is possible for you to bang the object yet not always get matricies output.

`sync:` synchronizes the depth, color, and skeleton frames to be within 1/60th of a second. If they are not within 1/60th of a second, the frames are discarded. If you set this value to be 1, it is possible for you to bang the object yet not always get matricies output.

`orientformat:` choice of skeleton joint orientation format/coordinates where 0=quaternion in hierarchical coordinates, 1=quaternion in absolute coordinates, 2=4x4 rotation matrix in hierarchical coordinates, 3=4x4 rotation matrix in absolute coordinates

`align:` choice of alignment of the color frame to the depth frame where 0=none, 1=color->depth, 2=depth->color (not that choice 2 is not yet implemented)

`iremitter:` enables or disables the infrared emitter; only Kinect for Windows hardware supports this functionality

`accel:` vector pointing in the direction of gravity in gravity units (where 1 unit = 9.81m/s^2). Full details in the [Kinect documentation](http://msdn.microsoft.com/en-us/library/nuisensor.inuisensor.nuiaccelerometergetcurrentreading.aspx).

`hardware:` identifies the model of Kinect hardware attached where 0=unknown, 1=Kinect for XBox, 2=Kinect for Windows

##User and Skeleton output#

###User Events#
User events are generated by enabling `@skeleton`. Events are a message or OSC method with only one level followed by an int32 which represents a player ID. The eight events currently output via the two formats are as follows:

    native OSC                 max route                
    -------------------------------------------------
    /new_user userID           new_user userID
    /lost_user userID          lost_user userID
    /calib_success userID      calib_success userID

Example native OSC output:

    /new_user 2
    /calib_success 2
    /lost_user 2

`new_user:` indicates a new person has been identified but full skeleton tracking is not yet available

`calib_success:` indicated the person's skeleton joints are now being tracked

`lost_user:` indicates the previously identified/tracked person has been lost. Caution, the numeric id may now be reused by the Kinect runtime.

The additional jit.openni events (calib_pose, calib_start, calib_fail, exit_user, reenter_user) are not supported at this time.

###User Center of Mass Data#
User center of mass data is generated when `@skeleton` is enabled. Once a person is identified, you will begin receiving center of mass messages.

    Examples of output given value of @skeletonformat:
    native OSC                 max route
    --------------------------------------------
    /user/userID x y z         user userID x y z

* `userid` is an int32 which represents a user id, the same as in the above user events
* `x, y, z` are float32 and their values are influenced by `@distmeter` and `@flipx`

Example native OSC output:

    /user/2 42.1323 -100.8237 1984.348

###Scene Floor Data#
Scene floor identification is generated when `@skeleton` is enabled. Once a floor is identified, you will begin receiving floor messages if `@flooronbang` is enabled. The floor values will stabilize over time. The values are influences by `@distmeters` and `@flipx`.

Remember that this same floor data is available in the `@floor` attribute and can be queried using standard Max messages like "getfloor". If this message is sent, its results will be output via dumpout outlet. 

    Examples of output given value of @skeletonformat:
    native OSC                 max route  
    ------------------------------------------------  
    /floor x y z i j k      floor x y z i j k     /floor x y z xn yn zn

* `x, y, z` are float32 and are coordinates for a point on the place
* `i, j, k` are float32 and are of a vector normal to the plane
* Natively, the Kinect SDK describes the clipping plane as the equation Ax + By + Cz + D = 0. Given the floor output of 6 floats, you can derive the native values:  
A = the i value given your choice of `@flipx`  
B = the j value  
C = the k value  
D = negative of y value in meters or mm

Example native OSC output:

    /floor 0.0 -925.784 0.0 0.128 0.9721 0.0472

###Skeleton Joint Data#
Skeleton joint data is generated when `@skeleton` is enabled and orientation can be optionally enabled with @skeleton=2. The x, y, z are real-world coordinates relative to the Kinect are output is influenced by `@distmeter` and `@flipx`. More info about joint positions is available at http://msdn.microsoft.com/en-us/library/hh973074.aspx

The optional orientation data can be output in four formats/coordinate spaces as controlled by `@orientformat`. The output format and values of the orientation data are different than with jit.openni. You will need to account for this in your patch logic/math.

The orientation data is output in your choice of a quaternion (4 floats) or 4x4 rotation matrix (16 floats). If you were to look at the 3x3 rotation matrix within the 4x4, the first three are the direction of the joint's +X axis given as a 3-vector in the chosen coordinate space, the second three are the +Y axis direction, and the third three are the +Z axis direction.

The coordinate space for the orientation data is in your choice of the absolute world coordinate space or in a hierarchical rotation coordinate space. This is different than OpenNI (which jit.openni uses) where rotations are relative to a T pose.

Details on the orientation data can bev found at http://msdn.microsoft.com/en-us/library/hh973073.aspx

The format of the native OSC message `@skeletonformat=0` with no orientation data:

    /skel/userid/jointname x y z confidence

The format of the native OSC message `@skeletonformat=0` with orientation data `@orientformat=0`:

    /skel/userid/jointname x y z confidence qx qy qz qw

The format of the native OSC message `@skeletonformat=0` with orientation data `@orientformat=2`:

    /skel/userid/jointname x y z confidence m11 m12 m13 m14 m21 m22 m23 m24 m31 m32 m33 m34 m41 m42 m43 m44

The format of the max route friendly message `@skeletonformat=1` with no orientation data:

    skel userid jointname x y z confidence

* `userid` is an int32 which represents a user id, the same user/player id as described in previous sections
* `x, y, z` are float32 and their values are influenced by `@distmeter` and `@flipx`
* `jointname` is one of the strings listed below; these are the same joint names as used by jit.openni

Supported `jointname` for all output formats are:

    head    neck    torso    waist
    l_shoulder    l_elbow    l_wrist    l_hand
    r_shoulder    r_elbow    r_wrist    r_hand
    l_hip    l_knee    l_ankle    l_foot
    r_hip    r_knee    r_ankle    r_foot

Example native OSC output `@skeletonformat=0 @distmeter=1` for a joint:

    /skel/2/r_shoulder -1.204 2.053 3.712 0.5

Example native OSC output `@skeletonformat=0 @distmeter=1 @orientformat=0` for a joint + orientation data:

    /skel/2/r_shoulder 0.21264 -0.229271 0.953592 1.0 0.586775 0.469815 0.567755 -0.335593