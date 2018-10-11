# Hyperbolic Circles

**Hyperbolic circles are not yet fully implemented. This is work in progress.**

A new circle in the hyperbolic plane is created with `HCircle(P,r)` 
where `P` is the center (type `HPoint`) and `r` is the radius.

`RandomHCircle()` creates a random circle with center created by `RandomHPoint()` and radius `-log(rand())`.

**To do**: `HCircle(A,B,C)` where `A,B,C` are three distinct, noncollinear points. [Not implemented]




### Associated Functions

+ `get_center(C)` returns the center of the circle.
+ `get_radius(C)` returns the radius of the circle.
+ `points_on_circle(C)` returns a 3-tuple of points that lie on the circle. [Not implemented]
+ `circumference(C)` [Not implemented]
+ `area(C)` [Not implemented]