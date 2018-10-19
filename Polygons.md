# Hyperbolic Polygons

Polygons are created as follows:
+ `HPolygon(P1,P2,...)` creates a new polygon from point arguments.
+ `HPolygon(point_list)` creates a new polygon from a one-dimensional array of points.
+ `HPolygon()` creates an "empty" polygon (no points).

`RandomHPolygon(n)` creates a random polygon with `n` sides. In addition, `RandomHPolygon(n,true)` creates a 
random polygon that does not self intersect. 

### Regular Polygons

The following functions create regular polygons (all sides have the same length and all angles have the same measure). The polygons are centered at the origin, the first vertex is on the positive x-axis and the others follow counterclockwise.
+ `equilateral(n,s)` creates a regular `n`-gon in which all sides have length `s`.
+ `equiangular(n,theta)` creates a regular `n`-gon in which all angles have measure `theta` (radians). 

### Legitimate Polygons

The `HPolygon` constructor is very permissive; *any* sequence of vertices may be passed. We provide the following functions
to ensure that the polygon is truly a polygon.
+ `polygon_check(P::HPolygon, quiet::Bool=false)` checks that the polygon has at least three vertices,
that the vertices are distinct, and that none of the angles are 0 or π. If `quiet` is set to `false`, then an 
explanation for why the polygon failed the check is printed. 
+ `is_simple(P::HPolygon)` returns `true` if the polygon does not self-intersect. Recommend using `polygon_check` first because the result might not be meaningful for a polygon that fails that test. 

### Vertex Order 

The vertices of an `HPolygon` are stored in a given order. 
Use `add_point!(X,P)` to append a point `P` to the end of the polygon `X`.  Use `endpoints(X)`.

If `T` is an `HTriangle`, then `HPolygon(T)` creates a polygon with the same vertices as `T`. Don't make any assumptions about their order. To be certain of the order, do this:
```
a,b,c = endpoints(T)
X = HPolygon(a,b,c)
```

*Note*: Vertices in the polygon `X` are held in a one-dimensional array `X.plist`. 
OK to look, but probably best to not touch.

### Triangulation

If `X` is a simple polygon (does not self intersect) then `triangulate(X)` returns a list of triangles that 
dissect `X`.


### Associated Functions

+ `add_point!(X,P)` appends the point `P` as the last vertex of the polygon `X`.
+ `endpoints(X)` returns a list of the vertices of `X` in the order in which they are held in `X`.
+ `npoints(X)` returns the number of points in `X`.
+ `angles(X)` returns a list containing the angles at each vertex. Note that angles always have measure from 0 to π.
+ `sides(X)` returns a list of line segments that are the sides of the polygon.
+ `area(X)` returns the area of `X` assuming `X` is simple.
+ `perimeter(X)` returns the sum of the lengths of the sides of `X`. Notes:
  + If `X` has 0 or 1 vertices, the result is `0.0`.
  + If `X` has 2 vertices, the result is twice the distance between those two points.
+ `in(p::HPoint, X::HPolygon)` returns `true` if `p` is on the boundary of or in the interior of `X`. Important that `X` passes `polygon_check` and `is_simple`, otherwise the result might not be meaningful. **Not implemented yet.**
