# Containers

One may keep a list of hyperbolic objects in a one-dimensional array (of type `Array{HObject,1}` if the list contains different sorts of objects such as points, lines, and so on). However, Julia's `Set` container doesn't work well because we don't have a reliable way to hash hyperbolic objects.

As a remedy, we provide the `HContainer` type which is an unordered collection of `HObject` elements. One creates a new `HContainer` as follows:
+ `HContainer()` creates a new, empty container.
+ `HContainer(A,B,C,...)` creates a new container including the listed items.

### Addition/Deletion

Use these functions to modify an `HContainer`:
+ `add_object!(C,X)` adds `X` to the container `C`.
+ `delete!(C,X)` deletes `X` from the container.

Note that these functions are rather inefficient because we need to test if `X` is in the container by comparing it to the (potentially) all the elements in `C`.

### Associated Functions

+ `in(X,C)` tests if `X` is in the container `C`.
+ `collect(C)` creates an array from the elements in `C`.
+ `length(C)` is the number of elements in `C`.

### Technical Note

Elements of an `HContainer` are held in a field named `objs` which has type `Set{HObject}`. 
To iterate over the elements of an `HContainer` one may choose to do this:
`for X in C.objs; #code; end`.


