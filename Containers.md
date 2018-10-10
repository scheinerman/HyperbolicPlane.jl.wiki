## Containers

One may keep a list of hyperbolic objects in a one-dimensional array (of type `Array{HObject,1}` if the list contains different sorts of objects such as points, lines, and so on). However, Julia's `Set` container doesn't work well because we don't have a reliable way to hash hyperbolic objects.

As a remedy, we provide the `HContainer` type which is an unordered collection of `HObject` elements. One creates a new `HContainer` as follows:
+ `HContainer()` creates a new, empty container.
+ `HContainer(A,B,C,...)` creates a new container including the listed items.



