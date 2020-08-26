One of the common questions about image sets made with ipole is the location of the jet and BH spin axis.

When the parameter `rotcam` is 0, as is default, the jet axis will always be North-South.  The camera orientation follows the coordinate Z axis, which aligns with the BH spin axis -- thus a BH with positive spin will point North, and negative spins South.

For images at low inclination theta < 90 (used for images of negative-spin systems), the "forward" jet is the +Z jet, which appears in the image North.  For images at high inclination (used for positive and zero-spin systems) the "forward" jet is the -Z jet and appears in the image South.  This might be easier to picture with the following animation:

![](https://github.com/AFD-Illinois/docs/blob/master/resources/inc_tilt.gif)

Orientations can be verified by plotting EVPA coherence -- in images with heterogeneous EVPA patterns, the forward jet will generally have coherent EVPA, whereas the counterjet will be scrambled, as in the example below.

![](https://github.com/AFD-Illinois/docs/blob/master/resources/evpa_unrotated.png)