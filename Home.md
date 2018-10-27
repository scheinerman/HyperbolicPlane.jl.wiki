# The Hyperbolic Plane

This is the documentation for the `HyperbolicPlane`  Julia module.

## Brief Introduction

In hyperbolic geometry, the customary Parallel Postulate is replaced by an alternative axiom that asserts that given a line *L* and a point *P* not on *L* there are two distinct lines through *P* that are parallel (do not intersect) *L*. This leads to the notion of a *hyperbolic plane* with properties that are quite different from those of the Euclidean plane. For example, the sum of the angles of a triangle is always less than π (180 degrees) and one can tile the entire plane with regular pentagons.

This module provides the basics of hyperbolic geometry such as points, line segments, lines, and polygons. 

### Poincaré Disk

There are various ways to represent hyperbolic geometry using ideas from Euclidean geometry. We have chosen to work in the [Poincaré Disk](https://en.wikipedia.org/wiki/Poincar%C3%A9_disk_model) model. In this model, hyperbolic points correspond to points in the interior of the unit disk centered at the origin. Hyperbolic lines correspond to (open) arcs of circles that whose end points are on the unit circle and meet that circle at right angles. (Diameters of the unit circle are also hyperbolic lines.)

There are various advantages to working in this model, but our motivation is the ability to visualize the entire hyperbolic plane in a single image. In addition, points in the hyperbolic plane then correspond exactly to complex numbers with absolute value less than 1.

## Getting Started

`HyperbolicPlane` is a registered Julia module and may be installed with the package manager:
```
pkg> add HyperbolicPlane
```
It depends on the 
[`SimpleDrawing`](https://github.com/scheinerman/SimpleDrawing.jl), 
[`LinearFractionalTransformations`](https://github.com/scheinerman/LinearFractionalTransformations.jl), 
and [`AbstractLattices`](https://github.com/scheinerman/AbstractLattices.jl)
modules (which should automatically be loaded). We suggest starting a REPL session as follows:
```
julia> using HyperbolicPlane, SimpleDrawing
```
See also sample code in the [`examples`](https://github.com/scheinerman/HyperbolicPlane.jl/tree/master/examples)
directory.


