# Hyperbolic Lines

A hyperbolic line, `HLine`, is specified by choosing two points on the unit circle in the complex plane. These points are stored as real values in the interval `[0,2π)`. 

Lines can be created by one of the following:
+ `HLine(P,Q)` where `P` and `Q` are distinct points. This returns the unique line through the two points. This can also be created using `P ∨ Q` (the `\vee` symbol).
+ `HLine(S)` where `S` is a line segment. This returns the line containing `S`.
+ `HLine(a,b)` where `a` and `b` are real numbers that give the angles.

`RandomHLine()` creates a random line by choosing two points on the unit circle uniformly at random.

### Associated Functions

+ `meet_check(L,LL)` determines if the two lines intersect.
+ `meet(L,LL)` gives the point of intersection of the two lines (or an error if they don't intersect). Also available as `L ∧ LL` (the `\wedge` symbol).
+ `point_on_line(L)` returns a point on the line. 
+ `points_on_line(L,n)` returns a list of `n` distinct points on `L`.
+ `perpendicular(L,P)` returns a line that is perpendicular to `L` that includes the point `P`. 
Also: `perpendicular(L)` returns an arbitrary perpendicular line to `L`.
+ `dist(L,P)`, or `dist(P,L)`, returns the distance from a point to a line. 
+ `same_side(P,Q,L)` determines if the points `P` and `Q` lie in the same (closed) halfplane determined by `L`. `L` may also be an `HSegment` or an `HRay`.

### Technical note

The `HLine` data type contains two `Float64` fields named `s` and `t`. The constructor ensures that `0 ≤ s < t < 2π`.
