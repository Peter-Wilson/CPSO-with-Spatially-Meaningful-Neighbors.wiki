## Triangulation

Triangulation in Computational Geometry is the decomposition of a polygon or set of points into a set of pairwise non-intersecting triangles in which all points in the set or edge in the polygon are an edge in at least one of newly the formed triangles. In n-dimensions, the triangles are instead represented as simplices (the n-dimensional equivalent). Triangulation
is mainly used in computer graphics to simplify complex shapes into easily drawn triangles, though the information gathered from this process can be utilized in a number of diﬀerent problems. An optimal triangulation is one that minimizes the total length of all the edges, otherwise known has having the minimum weight. What this means is, an optimal triangulation will, on average, connect all the points to their nearest neighbors. Deﬁnitively ﬁnding the optimal triangulation of a set of points is considered to be an NP-Hard problem, how ever, there are a number of triangulation algorithms that do a very good job of coming close to optimal.

## Delaunay Triangulation

Delaunay Triangulation (DT) is considered to be one of the most eﬃcient triangulation methods in computational geometry and often leads to optimal or close to optimal triangulations. This triangulation methodology creates a set of triangles such that the circumcircle of each triangle contains no other points. What this means is that if one were to draw a circle around every triangle where each point of the triangle lies on the circumference of that circle, no points will fall inside another triangles circle. This guarantees the the triangles are evenly spaced out and often results in a lower number of ’thin’ triangles.

![Delaunay Circumcircles](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Delaunay_circumcircles_vectorial.png)

The issue with Delaunay Triangulation is one of dimensionality. In 2-dimensions, Delaunay Triangulation can be done with a worst-case time complexity of just O(nlogn) which is one of the quickest methods for pseudo-optimal triangulation. However, it becomes increasingly diﬃcult to compute as dimensions increase making it a less viable solution to all
versions of problem. The majority of algorithms that compute Delaunay Triangulation are typically limited to just 2 and 3 dimensions. One way of computing DT in higher dimensions would be to increase the dimension by 1 (giving the value of the new dimension as |p|^2) and then computing the convex hull on those sets of points. However, as the dimensions increase even that becomes increasingly complex to compute. In 4-dimensions the best case algorithm will have a worst-case O(n^3) run time and in d-dimensions, it takes O(n^((d/2)+1)) time.




