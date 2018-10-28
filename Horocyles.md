# Horocycles

A *horocyle* is a curve in the hyperbolic plane that is perpendicular to a pencil of lines that meet a common ideal point. 

To create a horocycle, one specifies a point in the plane and an ideal point at infinity like this:
`Horocycle(P::HPoint,theta::Real)`.  See `pencil.jl` in the 
[`examples`](https://github.com/scheinerman/HyperbolicPlane.jl/tree/master/examples) directory.

The function `RandomHorocycle()` creates a random horocycle.