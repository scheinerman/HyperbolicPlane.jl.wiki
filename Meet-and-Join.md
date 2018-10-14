# Meet and Join

We implement the following operations for points, segments, and lines.

## Connecting Points

If `P` and `Q` are points:
+ `P + Q`  or `HSegment(P,Q)` is the line segment whose end points are `P` and `Q`.
+ `P ∨ Q`  or `HLine(P,Q)` is the line containing `P` and `Q`. 

If `P`, `Q`, and `R` are points:
+ `P+Q+R` or `HTriangle(P,Q,R)` is the triangle whose vertices are these three points.

## Intersection

If `A` and `B` are lines or line segments, then `meet_check(A,B)` determines if they have a point in common. To determine that point of intersection, use `meet(A,B)` or `A ∧ B`.
