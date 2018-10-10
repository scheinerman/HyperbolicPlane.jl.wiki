# Tesselations

A *tesselation* is a tiling of the (hyperbolic) plane by polygons. The `tesselation` function creates tesselations 
using congruent regular polygons. The function returns an `HContainer` holding the polygons.

Tesselations are defined by two parameters:
+ `n` is the number of sides of the polygons.
+ `k` is the number of polygons that meet at a vertex.

To create a tesselation, use `tesselation(n,k,depth)` where `depth` is a positive integer specifying how many "rings"
of polygons are created. (When `depth` equals one, only a single polygon is created.) In this version, the tiling 
is seeded with a polygon centered at the origin.

Alternatively, in `tesselation(n,k,depth,true)` the tesselation is seeded with `k` polygons containing the origin as a common vertex. Hence, when `depth` equals one, only `k` polygons are created.

The generation of a tesselation is computationally intensive. 

### Example
We recommend that you try this:
```
julia> using HyperbolicPlane, Plots

julia> C = tesselation(5,4,6)
HContainer of size 441

julia> plot(); draw(C); finish()
```




### Comment

The Euclidean plane has a rather limited set of tesselations by regular polygons: 
+ `(3,6)`: tiling by equilateral triangles.
+ `(4,4)`: tiling by squares.
+ `(6,3)`: tiling by regular hexagons.

By contrast, the hyperbolic plane has tesselations specified by `(n,k)` provided `2n < k*(n-2)`.