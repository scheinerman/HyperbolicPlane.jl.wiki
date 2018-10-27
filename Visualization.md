# Visualization

Using the `Plots` module, hyperbolic objects can be drawn on the screen. The key function is `draw()` which takes as argument an `HObject` or list of `HObjects` and draws them on the screen. It's best to start with an example:
```
julia> using HyperbolicPlane, SimpleDraw
julia> A = HPoint(1,0); B = HPoint(2,pi/2); S = A+B;
julia> newdraw(); draw(A,B,S,HPlane()); finish()
```
These commands draw the points `A` and `B` as dots, the segment `S` as an arc, the boundary of the hyperbolic plane as a dotted circle. The last line has three function calls that we explain here.
+ `newdraw()` is a `SimpleDraw` function that clears the drawing screen.
+ `draw()` draws the various objects on the screen (in the order they are given).
+ `finish()` adjusts the aspect ratio and removes the coordinate axes, grid lines, and legends.

The `finish()` function is also necessary at times to force the items drawn to appear on the screen. 

After these commands, one can continue like this to plot the midpoint of the segment:
```
julia> M = midpoint(S); draw(M); finish()
```

The `draw()` function may also be passed an `HContainer` to draw. This will result in all the elements of the container being shown on the screen, but the order in which they appear is not specified.

Figures may be saved as graphics files using the `savefig` function provided by `Plots`. 
```
julia> savefig("mypicture.pdf")
```

To modify how objects appear on the screen (color, line style, etc.) see the [Attributes](https://github.com/scheinerman/HyperbolicPlane.jl/wiki/Attributes) page.