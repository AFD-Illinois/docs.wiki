One of the common questions about image sets made with ipole is the location of the jet and BH spin axis.

When the parameter `rotcam` is 0, as is default, the jet axis will always be North-South.  The camera orientation follows the BH spin axis, which is equivalent to the coordinate Z axis -- that is, the BH spin axis always points North on the image.

For images at low inclination theta < 90 (used for images of negative-spin systems), the "forward" jet is the +Z jet, which appears in the image North.  For images at high inclination (used for positive and zero-spin systems) the "forward" jet is the -Z jet and appears in the image South.

Orientations can always be verified by plotting EVPA coherence -- the forward jet will have coherent EVPA whereas the counterjet will be scrambled, as in the example below.

![](https://github.com/AFD-Illinois/docs/blob/master/resources/evpa_unrotated.png)