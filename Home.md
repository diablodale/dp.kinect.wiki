The below documentation is being revised during the Beta period. Other than this, there is little documentation specific to dp.kinect. Until it is completed use the descriptive information available in the Max inspector for dp.kinect and look at the included demo patcher for usage examples.

The output of the external should be equivalent to jit.openni. Any difference is a bug and I request you report it at https://github.com/diablodale/dp.kinect/issues. The attributes have changed from jit.openni. This is intentional. You will often find an equivalent attribute.

##dp.kinect Setup#
* Windows 32-bit compatible OS (Windows 7 is recommended, Win8 has not been tested)
* Cycling74 Max/MSP/Jitter 5.1.9+
* Microsoft Kinect SDK v1.5+

##Major Features#
* image and depth sensor output in several formats and sizes
* player identification as related to the depth sensor output (playermap)
* User events (e.g. user seen, user lost, etc.)
* Skeleton joints with orientations, center of mass, floor with all in meters or mm
* User events, center of mass, and skeleton joints in an native OSC format or max route friendly format
* Near mode supported
* Multiple Kinects supported simultaneously
* Attributes to filter data based on confidence in the data
* Smoothing of skeleton data is configurable
* Camera field of view values, alignment, synchronization of depth/image
* Output is very compatible with the output of jit.openni to aid in migration
* and more...

##Max message support#
`bang:` the Kinect runtime to be queried for any updated data with optional waiting/blocking. AFter this, matrices, user events, user center of mass, and user skeletons are output from the outlets as configured using the dp.kinect configuration attributes.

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

`floor:` list of 6 floats representing the floor clipping plane. Its values are affected by `@flip` and `@distmeter`. For compatibility with jit.openni, the first 3 are the X, Y, Z coordinates for a point on the plane and the second 3 are the I, J, K of a normal vector. These will be the same values as are output with the floor OSC message. Natively, the Kinect SDK describes the clipping plane as the equation Ax + By + Cz + D = 0. Given the floor output of 6 floats, you can derive the native values:  
A = the I value given your choice of `@flipx`  
B = the J value  
C = the K value  
D = negative of Y value in meters or mm

`smoothing:` 5 floats representing your smoothing configuration, see detail at http://msdn.microsoft.com/en-us/library/jj131024

`skeleton:` choice of skeleton output where 0=off, 1=joints, 2=joints + orientation

`flooronbang:` cause the `@floor` values to be output via OSC on each bang

`colormap:` choice of colormap to be output on the 2nd outlet where 0=off, 1=RGB, 2=RGB from YUV, 3=YUV

`colormapres:` choice of resolution for colormap where 0=80x60, 1=320x240, 2=640x480, 3=1280x960. Not all resolutions are supported given Kinect hardware and colormap format.

`depthmap:` choice of depthmap to be output on the 1st outlet where 0=off, 1=depth, 2=depth + player index

`depthmapres:` choice of resolution for depthmap where 0=80x60, 1=320x240, 2=640x480. Not all resolutions are supported given Kinect hardware.

`depthonlyplayers:` filter the depthmap given identified players. Requires `@depthmap=2`

`depthfov, colorfov:` depth or color camera field of view as a list of two floats: horizontal vertical

`depthfocal, colorfocal:` depth or color camera focal length in pixels

`playermap:` choice of playermap to be output on the 4th outlet

`nearmode:` choice of enabling the Kinect's near mode support. Not all hardware supports this mode.

`depthoverflow:` enables output of depthmap overflow values

`skeletonformat:` choice for the format of messages on the 5th outlet where 0=OSC, 1=max route friendly

`posconfidence:` position confidence must be this value or higher; ranges from 0.0-1.0

`verbose:` enables verbose error messages to be output in the Max window

`idkinect:` set this to be the USB id for the Kinect associated with the dp.kinect. You can retrieve a list of possible ids using the message `getusbidlist`

`unique:` limit output of depth, color, ir, or playermap matricies where 0=always out a matrix on a bang, 1=only output unique matricies. If you set this value to be 1, it is possible for you to bang the object yet not always get matricies output.

`sync:` synchronizes the depth, color, and skeleton frames to be within 1/60th of a second. If they are not within 1/60th of a second, the frames are discarded. If you set this value to be 1, it is possible for you to bang the object yet not always get matricies output.

`orientformat:` choice of skeleton joint orientation format where 0=quaternion, 1=4x4 rotation matrix

`align:` enables the alignment of the color frame to the depth frame

##User and Skeleton output#

###User Events#
User events are generated by enabling `@skeleton`. Events are a message or OSC method with only one level followed by an int32 which represents a player ID. The eight events currently output via the two formats are as follows:

    native OSC                 max route                
    -------------------------------------------------
    /new_user userID           new_user userID
    /lost_user userID          lost_user userID
    ~~/calib_pose userID         calib_pose userID~~
    ~~/calib_start userID        calib_start userID~~
    /calib_success userID      calib_success userID
    ~~/calib_fail userID         calib_fail userID~~
    ~~/exit_user userID          exit_user userID~~
    ~~/reenter_user userID       reenter_user userID~~

Example native OSC output:

    /new_user 2
    /calib_success 2
    /lost_user 2

`new_user:` indicates a new person has been identified but full skeleton tracking is not yet available

`calib_success:` indicated the person's skeleton joints are now being tracked

`lost_user:` indicates the previously identified/tracked person has been lost. Caution, the numeric id may now be reused by the Kinect runtime.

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

# **DOCUMENTATION BELOW HAS NOT YET BEEN UPDATED FOR DP.KINECT **#

###Scene Floor Data#
Scene floor idenfication is generated by any scene generator configured in XML. Once a floor is identified by the generator, you will begin receiving floor messages if configured using the `output_scene_floor` attribute. When this wiki was written, the Primesense NITE scene generator outputs data where the floor point's X value is always 0.0, Z appears to stablize at 349.18811, and the remaining values change based on your physical setup.

Remember that this same floor data is available in the `scene_floor` attribute and can be queried using standard Max messages like "getscene_floor". When done, its results will be output via dumpout outlet. The x, y, z coordinates are by default in millimeters.

    Examples of output given value of skeleton_format attribute:
    native OSC                 max route                OSCeleton legacy
    --------------------------------------------------------------------------
    /floor x y z xn yn zn      floor x y z xn yn zn     /floor x y z xn yn zn

* `x, y, z` are float32 and are coordinates for a point on the place
* `xn, yn, zn` are float32 and are of a vector normal to the plane

Example native OSC output:

    /floor 0.0 -925.784 349.18811 0.128 0.9721 0.0472

###Skeleton Joint Data#
Skeleton join data is generated by any user generator with skeleton capability configured in XML. This jit.openni object currently outputs all OpenNI declared skeleton joint types for a tracked skeleton. By default, this object outputs joint position (mm) and orientation. The latter can be turned off using the `output_skeleton_orientation` attribute. Note that the orientation data is output as 9 floats. The first three are the direction of the joint's +X axis given as a 3-vector in the world coordinate system, the second three are the +Y axis direction, and the third three are the +Z axis direction.

The user generator from PrimeSense called NITE as of 8 August 2011 has only three possible confidence values [0.0, 0.5, 1.0]. If you filter out confidence=0.5 values, it is equivalent to turning off their skeleton heuristics. You can do this in the XML files to save some CPU cycles using the following

    <Node type="User">
        <Configuration>
            <Property type="int" name="SkeletonHeuristics" value="0"/>
        </Configuration>
    </Node>

The format of the native OSC message `skeleton_format=0` with orientation data is:

    /skel/userid/jointname x y z confidPosition Xx Xy Xz Yx Yy Yz Zx Zy Zz orientPosition

The format of the native max route friendly message `skeleton_format=1` with orientation data is:

    skel userid jointname x y z confidPosition Xx Xy Xz Yx Yy Yz Zx Zy Zz orientPosition

The format of the OSCeleton legacy message `skeleton_format=2`:

    /joint jointname userid x y z

* `userid` is an int32 which represents a OpenNI userID, the same userID as in the above events
* `jointname` is one of the strings listed below representing one of the declared OpenNI skeleton joint types
* All numbers except `userid` are float32 and are are defined by the `skeleton_value_type` attribute.

Supported `jointname` for all output formats are:

    head    neck    torso    waist
    l_collar    l_shoulder    l_elbow    l_wrist    l_hand    l_fingertip
    r_collar    r_shoulder    r_elbow    r_wrist    r_hand    r_fingertip
    l_hip    l_knee    l_ankle    l_foot
    r_hip    r_knee    r_ankle    r_foot

Example native OSC output `skeleton_format=0` for a joint:

    /skel/2/r_shoulder 1200.4 3050.3 4500.6 0.895

Example native OSC output `skeleton_format=0` for a joint + orientation data:

    /skel/2/r_shoulder 1200.4 3050.3 4500.6 0.895 1200.4 3050.3 4500.6 1200.4 3050.3 4500.6 1200.4 3050.3 4500.6 0.500