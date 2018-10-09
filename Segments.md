## Hyperbolic Line Segments

A new hyperbolic line segment is created with `HSegment` and specifying the end points: `HSegment(P,Q)`. Alternatively, `P+Q` creates the line segment joining `P` and `Q`.

`RandomHSegment()` creates a random line segment via two invocations of `RandomHPoint()`. 

### Associated Functions
+ `endpoints(S)` returns points `P` and `Q` that are the end points of the line segment.
+ `length(S)` returns the length of the line segment. 
+ `midpoint(S)` returns the midpoint of the line segment.
+ `in(P,S)` checks if the point `P` lies in the line segment `S`. Also: `P ∈ S`
+ `bisector(S)` returns the `HLine` that is the perpendicular bisector of the line segment `S`.
