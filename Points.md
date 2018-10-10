## Hyperbolic Points

Points in the hyperbolic plane are created with `HPoint`. There are a few variants:
+ `HPoint(r,theta)` creates a new point with polar coordinates `(r,theta)`. Note that `r` is distance from the origin in the hyperbolic plane and therefore may be large.
+ `HPoint(z)` where `z` is a complex number. This creates a hyperbolic point corresponding to the complex number `z` in the interior of the unit disk. We require `abs(z)<1` to hold. 
+ `HPoint()` is the same as `HPoint(0)`.

The function `RandomHPoint()` returns a random point in the hyperbolic plane.

### Associated Functions

+ `polar(P)` returns `(r,theta)`, the polar coordinates of `P`.
+ `dist(P,Q)` returns the distance between the two points. With one argument, `dist(P)` returns the distance from `P` to the origin.
+ `getz(P)` returns the complex number that represents `P` in the unit disk.
+ `collinear(P,Q,R)` tests if the three points are collinear.
+ `between(P,Q,R)` tests if the points are collinear and `Q` is between `P` and `R`.

```
julia> P = HPoint(2,pi/3)
HPoint(1.9999999999999998, 1.0471975511965976)

julia> polar(P)
(1.9999999999999998, 1.0471975511965976)

julia> getz(P)
0.38079707797788254 + 0.6595598864314599im

julia> dist(P)
1.9999999999999998
```
Note that the result of `dist(P)` is not `2.0` because of round off. 
We discuss this problem  [here](https://github.com/scheinerman/HyperbolicPlane.jl/wiki/Equality).

