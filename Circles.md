# Hyperbolic Circles

A new circle in the hyperbolic plane is created with `HCircle(P,r)` 
where `P` is the center (type `HPoint`) and `r` is the radius.

To create a circle that includes three noncollinear points, use
`HCircle(A,B,C)`. **Note**: Some triples of noncollinear points do not define a circle in the
hyperbolic plane. An error is generated in that case.  

`RandomHCircle()` creates a random circle with center at a `RandomHPoint()` and radius `-log(rand())`.


### Associated Functions

+ `get_center(C)` returns the center of the circle.
+ `get_radius(C)` returns the radius of the circle.
+ `points_on_circle(C)` returns a 3-tuple of points that lie on the circle. 
+ `circumference(C)` returns the circumference of the circle.
+ `area(C)` returns the area of the circle.
+ `in(P,C)` checks if the point is on the circumference of, or is interior to, the circle.