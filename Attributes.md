# Attributes

Every hyperbolic object may be assigned various attributes that govern how the object appears when passed to `draw()`. When an object is created, it is given a default set of attributes

### Setting Attributes

Attributes can be modified using the following functions.

+ `set_color(X,color)` specifies the object's color. The `color` parameter can be anything that `plot()` recognizes, e.g,. `:red`.
+ `set_radius(P,r)` specifies the size dot used to represent an `HPoint`. The default is `r=1`.
+ `set_thickness(L,t)` specifies the thickness used to draw segments, lines, triangles, polygons, or the boundary of the plane. The default is `t=1`.
+ `set_line_style(L,t)` specifies the style given to segments, lines, etc. The default is `:solid` (except for an `HPlane` in which case it is `:dot`).

The following attributes may only be applied to `HPlane` and `HCircle` objects:
+ `set_fill_color(X,color)` specifies the fill color.
+ `set_fill_alpha(X,alpha)` specifies the fill alpha value (from 0 for transparent to 1 for solid).
+ `set_no_fill(X)` removes the fill.

### Copy Attributes

When an object is copied or transformed, the copy does not inherit the attributes of the original. One can use `copy_attr(A,B)` to give `A` the attributes associated with `B`.

### Access to Attributes

Attributes associated with object `X` are held in `X.attr`. However, one can directly view and modify attributes using `X[...]` notation, e.g., `X[:linestyle] = :dot`. Be careful not to assign to an object an attribute that `plot()` can't handle. It's best to use the `set_xxx` functions described above. 
