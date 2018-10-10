## Transformations (Isometries)

Please refer to the 
[`LinearFractionalTransformations`](https://github.com/scheinerman/LinearFractionalTransformations.jl)
module. 

If `f` is a `LFT` (linear fractional transformation a.k.a. a Möbius transformation), then we can apply `f` to any hyperbolic object. This should be a transformation that maps the interior of the complex unit disk to itself; otherwise, the result may like outside the hyperbolic plane and be invalid. 

## Associated Functions

The following functions create `LFT`s that are isometries of the hyperbolic plane:
+ `rotation(theta)` returns a `LFT` that is a rotation of `theta` radians about the origin.
+ `move2zero(P::HPoint)` returns `f` with the property that `f(P)` is the origin.
+ `move2xplus(P::HPoint,Q::HPoint)` returns `f` such that `f(P)` is at the origin and `f(Q)` lies on the positive real axis. 

The following functions perform isometric transformations on their arguments (`HObject`s):
+ `reflect_across(X,L)` where `L` is an `HLine` or `HSegment` reflects the `HObject` `X` across the line (segment) `L`.
+ `-X` (unary minus) reflects `X` through the origin.
+ `X'` (adjoint) reflects `X` across the x-axis.

## Specialty `LFT`s

The following are `const` `LFT`s that may be useful to programmers. 
These do not map the interior of the unit disk to itself; 
as such, they are most useful when simply applied to complex values.
+ `HyperbolicPlane.in_up` is a `LFT` that maps the unit disk to the upper half plane.
+ `HyperbolicPlane.up_in` is `LFT` that maps the upper half plane to the unit disk.


