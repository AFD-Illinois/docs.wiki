One of the common questions about image sets made with ipole is the location of the jet and BH spin axis.

When the parameter `rotcam` is 0, as is default, the jet axis will always be North-South.  The camera orientation follows the coordinate Z axis, which aligns with the BH spin axis -- thus a BH with positive spin will point North, and negative spins South.

For images at low inclination theta < 90 (used for images of negative-spin systems), the "forward" jet is the +Z jet, which appears in the image North.  For images at high inclination (used for positive and zero-spin systems) the "forward" jet is the -Z jet and appears in the image South.  This might be easier to picture with the following animation:

![](https://github.com/AFD-Illinois/docs/blob/master/resources/inc_tilt.gif)

Orientations can be verified by plotting the EVPA of each pixel -- in images with heterogeneous EVPA patterns, the forward jet will generally have coherent EVPA, whereas the counterjet will be scrambled.  Following is a demonstration of this, courtesy of Signe Mason.  It adds a plot of EVPA (lower left) to one of traditional intensity similar to the above (upper left).  Also plotted are the linear and circular polarization fractions.  Coherent EVPA is clearly visible in the north as the camera backs away from the positive Z axis, then appears in the south as it nears -Z.  Image may take some time to load.

![](https://github.com/AFD-Illinois/docs/blob/master/resources/output_vmax0003_lnIfixed.gif)