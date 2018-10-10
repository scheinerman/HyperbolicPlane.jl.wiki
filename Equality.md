## Equality Checking

Numerical rounding makes exact equality checking problematic. This issue arises when testing if two points are the same, or if a point lies on a particular line, and so on. Our solution is this: If the agreement is "close enough" then we return `true` to the query. 

The function `equality_threshold` is used to inspect and change the tolerance level. The initial value for this level is `100` which roughly means we allow discrepancies of size up to `100*eps(1.0)` (this is around `2e-14`). 


```
julia> A = HPoint(3,5.1)
HPoint(3.0, -1.1831853071795868)

julia> B = HPoint(0.5,1)
HPoint(0.49999999999999983, 1.0)

julia> M = midpoint(A,B)
HPoint(1.3286092780885996, -1.1393375724504775)

julia> in(M,A+B)
true

julia> equality_threshold(0)
0

julia> in(M,A+B)
false
```