There are several outlets on dp.kinect which provide jitter matrix-based data. By default, there are four outlets of matrix data. You can enable an optional fifth outlet for an OpenGL point cloud.

###Depthmap (Outlet 1)#
The first outlet provides a jitter matrix of depth pixels if the `@depthmap` attribute is enabled. There are multiple attributes which alter the behavior to generate this matrix and its data within. Please consult the [attribute documentation](wiki/Attributes).

###Color Image (Outlet 2)#
The second outlet provides a jitter matrix of color pixels if the `@colormap` attribute is enabled. There are multiple attributes which alter the behavior to generate this matrix and its data within. Please consult the [attribute documentation](wiki/Attributes). The Kinect v1 hardware is bandwidth limited. It can not provide a color image and infrared image at the same time.

###Infrared Image (Outlet 3)#
The third outlet provides a jitter matrix of infrared pixels if the `@irmap` attribute is enabled. There are multiple attributes which alter the behavior to generate this matrix and its data within. Please consult the [attribute documentation](wiki/Attributes). The Kinect v1 hardware is bandwidth limited. It can not provide a color image and infrared image at the same time.

###Playermap (Outlet 4)#
The fourth outlet provides a jitter matrix of player identification pixels if the `@playermap` attribute is enabled. There are multiple attributes which alter the behavior to generate this matrix and its data within. Please consult the [attribute documentation](wiki/Attributes).

Each pixel of the playermap matrix matches to the identical row/column pixel in the depthmap matrix. The value of the pixel in the playermap is an integer. This integer is the same playerID that is used throughout the [message-based data](wiki/Message-based-Data) to uniquely identify users seen by the Kinect.

This enables a mapping for every pixel in a depthmap if any (and which) player is associated with it. This could be used to mask/filter matrix data. A common use is to mask the depthmap based on players. This can be done automatically by enabling the attribute `@depthonlyplayers`.

###OpenGL Point Cloud (Optional Outlet 5)#
By default, there are only four matrix outlets. You can enable this optional fifth outlet by typing the optional argument `gldepth` when you create your dp.kinect object. For example:

    dp.kinect gldepth @depthmapres 1 @depthmap 1 @type float32

The matrix output on this fifth outlet is a [OpenGL matrix](http://cycling74.com/docs/max6/dynamic/c74_docs.html#jitterappendixb) having 3 planes, the same dimensions as the depthmap, and consisting of floating point values representing the real-world x, y, z location of every depth pixel in the depthmap. You can send this matrix to the first inlet of a jit.gl.mesh to create a point cloud.