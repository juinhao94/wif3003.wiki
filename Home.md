![](https://1.bp.blogspot.com/-wO4ZRLL0IqE/XsTj67CrBxI/AAAAAAAADaI/mUBM9MUv8tYQ_lHpTdOCssXLNpTH8leTACK4BGAYYCw/s1600/Slide1.PNG)

***

We are required to build a simple game using multithreading. The game that we build will accept three arguments, n, t, and m, where n >> t. After receiving the arguments, the program will sequentially create n random points. The points are floating point (floats or doubles) coordinates in a 1000 x 1000 region. NO two points should overlap. Each point is represented as an object containing the coordinates.

After that, our program will launch t threads. Each thread will randomly pick a pair of points to add an edge between them. Use an appropriate data structure to store the pair of connected points. However, NO point should be connected with more than one other point, i.e. each point could be used to form at most one edge (locking needed when forming an edge).

This program will run for m seconds, or when any one thread has failed to form a single edge after 20 attempts. The number of edges each thread has successfully created will be displayed.
