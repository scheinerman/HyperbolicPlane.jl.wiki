## Tesselations

A *tesselation* is a tiling of the (hyperbolic) plane by polygons. The `tesselation` function creates tesselations 
using congruent regular polygons. The function returns an `HContainer` holding the polygons.

Tesselations are defined by two parameters:
+ `n` is the number of sides of the polygons.
+ `k` is the number of polygons that meet at a vertex.

The Euclidean plane has a rather limited set of tesselations by regular polygons: 
+ (3,6): tiling by equilateral triangles.
+ (4,4): tiling by squares.
+ (6,3): tiling by regular hexagons.

By contrast, the hyperbolic plane has tilings (n,k) provided 