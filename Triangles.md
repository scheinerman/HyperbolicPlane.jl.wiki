# Hyperbolic Triangles

Triangles are created by `HTriangle(A,B,C)` where `A,B,C` are points. This may also be done as `A+B+C`. 

If `S` is a line segment and `P` is a point, then `S+P` creates the triangle whose vertices are `P` and the end points of `S`. 

`RandomHTriangle()` returns a triangle with vertices at three random points.

### Associated Functions

+ `endpoints(T)` returns a triple containing the three vertices.
+ `angle(A,B,C)` returns the angle between the line segments `BA` and `BC`.
+ `angles(T)` returns the three vertex angles of the triangle (in ascending order).
+ `area(T)` returns the area of the triangle. 
+ `perimeter(T)` returns the perimeter (sum of the lengths of the sides) of `T`.
+ `interior_point(T)` returns a point in the interior of `T`.
+ `in(P,T)` checks if the point is on the boundary of, or interior to, the triangle. 