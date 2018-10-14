**UNDER CONSTRUCTION** 


# Rays


A hyperbolic ray, `HRay`, is created either by specifying a vertex and a direction at infinity, or with two points: 
+ `HRay(P::HPoint, theta::Real)` is a ray from `P` pointing to infinity in direction `theta`.
+ `HRay(A::HPoint, B::HPoint)` is a ray with vertex `A` through `B`.

`RandomHRay` creates a random ray.


### Associated Functions

+ `get_vertex(R)` returns the point that's the vertex of `R`.