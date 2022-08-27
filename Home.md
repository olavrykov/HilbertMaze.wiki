Welcome to the HilbertMaze wiki!

### English version

You can find [another solution](https://app.codility.com/demo/results/training9WWFXU-EWC/) as well and, take a look at [codility](https://app.codility.com/programmers/trainings/2/hilbert_maze/) for problem description

The presented solution algorithm consists of two steps

First, we recognize the positions of two starting points in terms of quadrants

Second, we find the path with simple rules:

 a) if two points belong to different levels, we build a "way out" to the upper level for the lower point

 b) if two points belong to different quadrants, we build a "way out" to the upper level for both points

 c) if the path exists, the answer is found, else do like at point b)

 d) at the first level we build a path on a perimeter

All of the above checks are easily implemented in transformed coordinates, the complexity of this approach is O(N), where N is the rang of the Hilbert maze.

### Details

Consider each maze can be represented with a central point (x,y), dimension d and its direction. So, rectangle of any maze is ((x-d, y-d), (x+d, y+d)). Direction values: - 0,1,2,3 (North, East, South, West)

To implement the necessary checks, we introduce transformed coordinates and two different classes for points with the same structure (for clarification purposes)

With the transformed coordinates, we can easily determine whether a point lies on the vertical or horizontal axis of the maze, or on its perimeter.

As well we can determine if the path exists, considering the limitation of "chained" mazes, and calculate the cost of "way out"

The only values we deal with are: axes (x=0 or y=0) and perimeter (x=d or x=-d or y=d or y=-d)

This is because on every step we build "way out" to place a point on the perimeter of the maze which in turn becomes a point on the axis or on the perimeter of the upper maze

As mentioned above, the algorithm stops when two points are in the common maze and the path can be found. If the situation doesn't arise till the upper level, we chose the smallest path on the perimeter of the uppermost maze

As for the transformation method, we use the rotation matrix and offset of the maze center
