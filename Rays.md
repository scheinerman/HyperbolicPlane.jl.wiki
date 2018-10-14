**UNDER CONSTRUCTION** 


# Rays


A hyperbolic ray, `HRay`, is created either by specifying a vertex and a direction at infinity, or with two points: 
+ `HRay(P::HPoint, theta::Real)` is a ray from `P` pointing to infinity in direction `theta`.
+ `HRay(A::HPoint, B::HPoint)` is a ray with vertex `A` through `B`.

`RandomHRay` creates a random ray.


### Associated Functions

+ `get_vertex(R)` returns the point that's the vertex of `R`.


## TO DO LIST

+ `HLine(R::HRay)` -- extend a ray into a line
+ `point_on_ray(R::HRay)` -- return a point on R
+ `draw(R::HRay)`
+ `meet` of rays with each other, lines, segments
+ `reflect_across` 
