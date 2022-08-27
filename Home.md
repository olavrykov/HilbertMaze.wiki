Welcome to the HilbertMaze wiki!

### English version

The solution algorithm consists of two steps

First, we recognize the positions of two starting points in terms of quadrants

Second, we try to find the path with simple rules:
> a) if points belong to different levels, we build a "way out" to the upper level for the lower point

> b) if points belong to different quadrants, we build a "way out" to the upper level for both points

> c) if the path exists, it is a solution, else like b)

> d) at the first level we build a path on a perimeter

All of the above checks are easily implemented in transformed coordinates, the complexity of this approach is O(N), where N is the level of the Hilbert maze.
