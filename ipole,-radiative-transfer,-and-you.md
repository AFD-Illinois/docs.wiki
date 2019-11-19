ipole
=====

```ipole``` is a "observer-to-emitter" radiative transfer code that produces polarized images from iharm3d-format GRMHD fluid dump files. It does this by first tracing the paths of light (geodesics) from a specified camera position towards the black hole through the fluid data in the computational domain. After, it takes these geodesic paths and integrates the equations of (polarized) radiative transfer forwards along the geodesics through the fluid to the camera. Some details of the implementation are provided below.

the camera
------

The camera in ```ipole``` is located at a user-specified position in real space, denoted by the contravariant 4-position ```Xcam[4] = { xt, xr, xh, xp }``` where each component is given in "internal geodesic coordinates", most likely [FMKS](https://github.com/AFD-Illinois/docs/wiki/Coordinates). To aid the user in translating between conventional KS (or BL) coordinates and the internal coordinate system, ```ipole``` accepts (expects) to be given the camera location in terms of KS radius (in M := GM/c<sup>2</sup>), inclination (in degrees), and azimuth (also in degrees). Note that at large radius, these three quantities are equivalent to their BL counterparts up to an arbitrary definitional constant offset in azimuth.

The ```ipole``` camera is implemented as a pinhole camera. In practice, this means that the geodesics corresponding to each camera "pixel" all intersect at ```Xcam``` but have slightly different headings, written in terms of the contravariant 4-wavectors ```Kcon[4]```. These headings are equally spaced in the local orthonormal frame and spanning a range on the sky at the camera corresponding to the ```fov``` parameter. More concretely: Given an input target "field of view" at the black hole ```DX``` in units of M, ```ipole``` calculates the corresponding field of view ```fov = arctan[ DX / rcam ]``` where ```rcam``` is the distance between the camera and the black hole in units of M.

One has several choices to make in choosing a basis for the orthonormal frame at the camera. The following choices are conventional in radiative transfer codes and are motivated by several considerations. Hereafter, we use ```Vtetradcon``` to express the contravariant components of the 4-vector ```Vcon``` in the tetrad basis. 

1. The zeroth component in the tetrad basis ```Vtetradcon[0]``` is directed along the zeroth component of the internal coordinate basis.
2. The third component in the tetrad basis is aligned radially outward from the black hole such that ```Vtetradcon ~ (1,0,0,1)``` corresponds to a v.v=0 wavevector with ```Vtetradcon[2] = 0``` and either zero impact parameter ```Vtetradcov[3] = 0``` or a "fixed background" condition ```Vtetradcon[3] = 0```.
3. The first component in the tetrad basis is aligned along an un-rotated camera's x-like direction, i.e., it is perpendicular to the projection of the black hole spin axis on the image.
4. The second component in the tetrad basis is orthogonal to the first component in the image plane and is thus parallel to the projection of the black hole spin axis on the image.




