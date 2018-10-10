## Hyperbolic Polygons

Polygons are created as follows:
+ `HPolygon(P1,P2,...)` creates a new polygon from point arguments.
+ `HPolygon(point_list)` creates a new polygon from a one-dimensional array of points.
+ `HPolygon()` creates an "empty" polygon (no points).

The vertices of an `HPolygon` are stored in a given order. 
Use `add_point!(X,P)` to append a point `P` to the end of the polygon `X`. 

If `T` is an `HTriangle`, then `HPolygon(T)` creates 