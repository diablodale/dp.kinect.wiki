dp.kinect supports a normal compliment of Max attributes plus the following. They are grouped here in the same way they are visibly grouped in the Max inspector. Defaults are within brackets [] after the attribute name below, for example: `myattributename [off]`

### Audio and Speech #

`autogain [off]` Automatic gain control for audio.

`echocancel [off]` Echo cancellation for audio. Enable this if you will be playing sound from your computer.

`silenceprecise [OS specific]` The number of milliseconds of silence needed before completing a recognition. This attribute is used when the recognition is **not ambiguous**. For example, in a grammar which has two sentences, "new game please" and "new game", a non-ambiguous recognition would be "new game please."

`silencevague [OS specific]` The number of milliseconds of silence to wait before completing a recognition. This attribute is used when the recognition is **ambiguous**. For example, in a grammar which has two sentences, "new game please" and "new game", an ambiguous recognition would be "new game." The value of this attribute must be greater than `silenceprecise`.

`soundinfo [0. 0. 0.]` Three floats which represent the current information about sound the Kinect detects. In order it is: the energy of the sound 0.0->1.0, the sound location as degrees off the center axis, and the confidence of the sound location.

`soundinfooutput [off]` Enables calculation and output of `soundinfo`. You can choose for it to be off, available only on the attribute, or on the attribute + sent out on the OSC/skeleton outlet. 

`speechadapt [on]` Enables constant adaptation of speech recognition to adjust for the current speaker(s). This can cause problems over time in noisy environments or where there are a great number of speakers (in a kiosk environment, for example). For these scenarios and long recognition sessions (a few hours or more), it may be beneficial to turn off adaptation of the acoustic model. This will prevent recognition accuracy from degrading over time and lessen memory usage.

`speechconf [normal]` Your choice (high, normal, no filter) of what speech to be recognized. Your selection and better will be output. For example, the default (normal) will output speech it recognized as having normal confidence or high confidence.

`grammarfile []` The path to the speech recognition grammar file. It is an [GRXML](http://msdn.microsoft.com/en-us/library/hh361658%28v=office.14%29.aspx) file as defined by the [W3C standards](http://www.w3.org/TR/speech-grammar/). The Kinect recognition engine is tuned for command/response type grammars and does not support real-time dictation.

`speechlocale [en-us]` The Kinect supports multiple languages for speech recognition. Set this attribute to an installed language pack combination, for example: fr-fr, de-de, en-gb, ja-jp, es-es. The US English (en-us) language pack is included with the standard Kinect driver setup. You can download [additional language packs](http://go.microsoft.com/fwlink/?LinkID=248679).

`speech [off]` Enables speech recognition and, optionally, speech interference information. All speech recognition or interference information will be output on the OSC/skeleton outlet.

### Color Camera Settings #

The following attributes can be reset to their defaults by sending the message `resetcolor` to dp.kinect.

`autoexposure [on]` Determines if automatic exposure is enabled.

`autowhitebalance [on]` Determines if automatic white balance is enabled.

`backlight [0 = average brightness]` Sets the backlight compensation mode. The value is one of: 0=average brightness, 1=center priority, 2=lowlights priority, 4=center only.

`brightness [0.2156]` Determines the brightness. The range is 0.0 -> 1.0.

`contrast [1.0]` Determines the contrast. The range is 0.5 -> 2.0.

`exposure [4000]` Determines the exposure time in increments of 1/10,000 of a second. The range is 0.0 -> +max.

`frameinterval [0.0]` Determines the frame interval in increments of 1/10,000 of a second. The range is 0.0 -> +max.

`gain [1.0]` Determines the gain, which is a multiplier for the RGB color values. The range is 1.0 -> 16.0.

`gamma [2.2]` Determines the gamma, which is a nonlinear operation for coding luminance data in the color image. The range is 1.0 -> 2.8.

`hue [0.0]` Determines the hue, which describes the shade of a color. The range is +/–22.0.

`powerfreq [0 = disabled]` Determines the power line frequency filter applied to the color image. This may improve your color image in the presence of flickering or scan rates of light sources. It is one of the following values: 0=disabled, 1=50Hz, 2=60Hz.

`saturation [1.0]` Determines the saturation, which is the colorfulness of a color relative to its own brightness. The range is 0.0 -> 2.0.

`sharpness [0.5]` Determines the sharpness, which describes the amount of detail visible. The range is 0.0 -> 1.0.

`whitebalance [2700]` Determines the white balance, which is a color temperature in degrees Kelvin. The range is 2700 -> 6500.

### Face Tracking #
Below are the attributes related to face tracking. Please also reference the [face tracking message output](https://github.com/diablodale/dp.kinect/wiki/Message-based-Data#face-tracking) to understand more details on the output.

`faces [0]` Number of faces to track. Kinect v1 can track up to two faces. When enabled, it will output messages related to the 2D bounding box of the face, rotation, translation, and the scale relative to the standard face model.

`face2dpoints [0]` Enables output of 2D points in color camera coordinate space that describe the face. It is one of the following values: 0=disabled, 1=Kinect v1 detailed points, 2=Kinect v2 basic points, 3=Kinect v2 detailed points.

`facesuau [0]` Enables output of shape units (SUs) and animation units (AUs) for the tracked faces. It is one of the following values: 0=disabled, 1=Kinect v1 SU/AUs, 2=Kinect v2 SU/AUs.

`face3dmodel [0]` Enables output of a 3D model of the face in local face coordinate space. Unfortunately, Microsoft provides little documentation on this feature other than it being based on the [Candide-3 model](http://www.icg.isy.liu.se/candide/). It is one of the following values: 0=disabled, 1=output a list describing counterclockwise triangles with each triangle as a group of 9 values representing three 3D vertices, 2=will output a long list of indices and then a long list of 3D points in that index order where the index value is used as a lookup to find the index'th 3D point in the second list.

`facerate [33]` face tracking sample rate in ms

### Physical #

`accel [0. -1. 0. 0.]` Four float vector (x, y, z, w) pointing in the direction of gravity in gravity units (where 1 unit = 9.81m/s^2). The coordinate system is centered on the sensor, and is a right-handed coordinate system with positive z in the direction the sensor is pointing at. In the default sensor rotation (horizontal, level placement), this will return the vector (0, -1.0, 0, 0). The w value of the Vector4 is always set to 0.0.

`colorfocal [hardware dependent]` Color camera focal length in pixels.

`colorfov [hardware dependent]` Color camera field of view in degrees as a list of three floats: horizontal, vertical, diagonal.

`depthfocal [hardware dependent]` Depth camera focal length in pixels.

`depthfov [hardware dependent]` Depth camera field of view in degrees as a list of three floats: horizontal, vertical, diagonal.

`elevation [0]` Get or set the physical elevation angle of the Kinect; there are safety limits imposed by design. It is possible to set this elevation attribute to a value not possible to reach due to the motor and joint design. If you do so, then the Kinect motor will reach its limit and stop. If you then query this attribute, it will then provide the actual elevation the Kinect was able to reach.

`floor [0. 0. 0. 0. 0. 0.]` List of 6 floats representing the floor clipping plane. Its values are affected by `@flip` and `@distmeter`. For compatibility with jit.openni, the first 3 describe the x, y, z coordinates for a point on the plane and the second 3 are the i, j, k of a vector normal to the plane. These same values are output with the floor OSC message. An example of usage is to send the x, y, z point coordinates to the `@position` attribute on a jit.anim.node and the i, j, k normal vector to the `@lookat` attribute on that same jit.anim.node.

Natively, the Kinect SDK describes the clipping plane as an equation. Given the floor output of 6 floats, you can derive the native Kinect SDK values as follows:

    Ax + By + Cz + D = 0
    A = i value of the normal vector; negate if `@flipx = 1` 
    B = j value of the normal vector 
    C = k value of the normal vector 
    D = -y value of the point on the plane; in meters or mm by `@distmeter`

`gravrot [off]` Enable or disable rotation of the Kinect relative to gravity to be sent out the OSC/skeleton output on every bang. The output is a message of 4 floats representing an angle of rotation in degrees around a vector (a, x, y, z). An example of usage is to set the `@rotate` attribute on a jit.anim.node to these values.

`hardware [unknown]` Identifies the model of Kinect hardware attached where 0=unknown, 1=Kinect for XBox, 2=Kinect for Windows. This value is not always specific and may require the Kinect to be open and operating.

`idkinect [unknown]` Identifies the USB id for the specific Kinect associated with this specific dp.kinect. This enables multiple Kinects to be used on a single Windows computer. You can retrieve a list of possible USB ids by sending the message `getusbidlist` to dp.kinect.

`imageuntwist [off]` Needed degrees of rotation to rotate (re-orient) the depth, color, and ir maps so that pixels at the top are away from gravity and pixels at the bottom are towards gravity. An example of usage is to set the `@theta` attribute of jit.rota to this value (converted to radians) and then send the color image matrix from dp.kinect to jit.rota. This message sent out the OSC/skeleton output on every bang

`iremitter [on]` Enable or disable the infrared emitter on the Kinect sensor. The Kinect for Xbox v1.0 hardware does not support this functionality.

`verbose [off]` Enable or disable verbose error and warning messages to be output in the Max window to aid debugging.

### Visual #

`colormap [off]` Choice of colormap to be output on the 2nd outlet where 0=off, 1=RGB, 2=RGB from YUV, and 3=YUV. Kinect v1 hardware does not have enough bandwidth to output color and IR data at the same time. **Warning** that all known versions of Max 5, 6, and 7 incorrectly manipulate YUV data. You will have slight shifts in tint, saturation, and brightness. This is a core Max bug. If you need high color fidelity, then work with RGB matrices.

`colormapres [640x480]:` Choice of resolution for colormap where 0=80x60, 1=320x240, 2=640x480, and 3=1280x960. Not all resolutions are supported given Kinect hardware capabilities and `@colormap` choice.

`type [long]` choice of number format for depthmap matrix: long, float32, or float64.

`depthmap [off]` Choice of depthmap to be output on the 1st outlet where 0=off, 1=depth, and 2=depth+player indices.

`depthrange [standard]` Choice of depth ranges: 0=standard, 1=overflow values, and 2=extended/no limit. The Kinect SDK provides more information on [depth ranges](http://msdn.microsoft.com/en-us/library/hh973078.aspx#Depth_Ranges).

`depthmapres [640x480]` Choice of resolution for the depthmap where 0=80x60, 1=320x240, and 2=640x480. Not all resolutions are supported given Kinect hardware capabilities.

`flooronbang [off]` Choice on/off to output the `@floor` attribute values via OSC/route outlet for every bang. More efficient than querying the attribute if you need the data on every bang.

`irtype [long]` Choice of the number format for the infrared (IR) matrix output. Available options are char, long, float32, or float64. Choosing char results in a loss of precision.

`irmap [off]` Choice on/off of infrared (IR) matrix data to be output on the 3rd outlet. Kinect v1 hardware does not have enough bandwidth to output color and IR data at the same time.

`irmapres [640x480]` Choice of resolution for the IR matrix where 0=80x60, 1=320x240, and 2=640x480. Not all resolutions are supported given Kinect hardware.

`nearmode [off]` Choice on/off to enable the Kinect's [near mode support](http://msdn.microsoft.com/en-us/library/hh973078.aspx#Depth_Ranges). It enables tracking users as close to the sensor as 0.4 meters while also reducing the maximum to 3 meters. Not all Kinect hardware supports this mode.

`playermap [off]` Choice on/off of playermap matrix data to be output on the 4th outlet. `@depthmap` must be 2=depth+indices to output this matrix.

`seated [off]` Choice on/off of the skeleton tracking optimization for [seated people](http://msdn.microsoft.com/en-us/library/hh973077.aspx).

`skeleton [off]` Choice of skeleton tracking output via OSC/route on the 5th outlet where 0=off, 1=joints, and 2=joints + orientation of joints.

`sync [off]` Choice on/off to enable synchronization of the depth, color, IR, and skeleton frames to be within 1/60th of a second. If they are not within 1/60th of a second, the frames are discarded. Therefore, if you set this value to be on (1), it is possible for you to bang the object yet not have matrices output.

`unique [off]` Choice on/off to limit output of depth, color, IR, or playermap matrices to be 0=always output on a bang or 1=only output when unique. Therefore, if you set this value to be on (1), it is possible for you to bang the object yet not have matrices output. This is **much** more efficient than using a jit.change object.

`waittime [100]` The number of milliseconds to wait for frames of data from the Kinect hardware. The default value is likely the best.

### Visual Adjustment #

`align [off]` Choice of alignment for the color frame to the depth frame where 0=none and 1=color aligned to the depth frame.

`depthonlyplayers [off]` Choice on/off to enable filtering of the depthmap matrix data to only represent those depth pixels associated with tracked people. Requires `@depthmap=2 (depth+player indices)`

`distmeter [on]` Choice on/off for all distance measurements to be in 0=millimeters or 1=meters.

`flipx [off]` Choice on/off to enable flipping/negating the X axis values for all data output.

`gravsmooth [0.05]` A value from 0.0 to 1.0 which adjusts the amount of smoothing applied to gravity values. This attribute most visibly affects the responsiveness/smoothness of `@rotatemethod=2 (gravity)`.

`irgamma [1.0]` A value from 0.0 to +max which applies a traditional gamma adjustment to the irmap values. This could be used to brighten dim areas of the infrared image without overexposing the entire image.

`posconfidence [0.5]` Sets the confidence filter for skeleton positions. The confidence of a skeleton position must be this value or higher. There are only three possible confidence values [0.0, 0.5, 1.0] from the Kinect hardware. Therefore, the default allows only values of normal and high confidence.

`rotatemethod [off]` Choice of the adjustment applied to all data output based on the physical rotation of the Kinect. It can be 0=off, 1=simple elevation, or 2=gravity by multiple axes.

`orientformat [quaternion hierarchical]` Choice of skeleton joint orientation format/coordinates where 0=quaternion in hierarchical coordinates, 1=quaternion in absolute coordinates, 2=4x4 rotation matrix in hierarchical coordinates, and 3=4x4 rotation matrix in absolute coordinates. You must set `@skeleton=2(joints+orientation)` to receive the orientation data in your chosen format.

`skeletonformat [OSC]` Choice for the format of messages output on the 5th outlet where 0=OSC and 1=max route friendly.

`smoothing [0.5 0.5 0.5 0.05 0.04]` Five floats representing your choice of smoothing for skeleton data. The default is tuned for gesture recognition in games (some smoothing, little latency, and only filters out small jitters). These values **may not** be best for your needs. Please [read the detail Microsoft provides](http://msdn.microsoft.com/en-us/library/jj131024) which includes other suggested values for specific scenarios.

`translate [0. 0. 0.]` Represents the x, y, z, coordinate translation of the Kinect from the origin. The relationship to this origin is used to adjust all data output by the Kinect.