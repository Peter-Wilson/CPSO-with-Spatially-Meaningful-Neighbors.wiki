# Experiment Background
The mark of a good PSO algorithm is one that can hit or get very close to the optimal result on a consistent basis. As such, it is important that the robustness of the algorithm is tested against other similar algorithms to see how it compares. In this case, ”Robustness” refers to the percentage of successful runs and the number of iterations required to reach that success over the course of 50 runs. A successful run is one that reaches the threshold for the optimal solution before the maximum number of iterations is reached. The thresholds vary per function (see 4.3) but the max number of iterations is set to a constant 10,000 iterations for all tested algorithms. To make the iterations equivalent for all the various types of PSO algorithms, the total number of particles per algorithm type is divided evenly amongst all available swarms. This means each iteration evaluates the same number of particles regardless of swarm count. The resulting tables are structured as such that the algorithm being tested is in the ﬁrst column, followed by the number of particles used in that calculation. Next is the percentage of successful runs with the average iterations for tests using the Star Topology followed by tests using the Spatially Meaningful Neighbors Topology. The best runs are those that have the highest success percentage while also taking the least number of iterations to achieve it. It is to be noted that if the run was not successful, it’s iteration count does not factor into the average iterations for the test. The Spatially Meaningful Neighbors Topology was not tested for PSO since it has already been determined that the method shouldn’t be used for swarms larger than 3 dimensions. For this ﬁrst experiment, tests were run against problems of 6-dimensions to see if the Delaunay Triangulation calculations led to noticeable improvements.

# Results
## Rastrigin
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Rastrigin-Small.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Rastrigin-small.PNG)

The table details the results of the Rastrigin function against all tested algorithms over the course of 50 runs. Of all 4 algorithms tested, the standard PSO has the lowest success rate as well as the highest average iteration count for the runs that were successful. The CPSO-S algorithm was able to converge on the success threshold 100% of the time regardless of the number of particles used. In this case, the new topology on average led to fewer average iterations, though that is the only case that holds true for in the Rastrigin runs. For the CPSO-Sk tests, the Spatially Meaningful Neighbors topology consistently led to better results having one more successful run on each test, though requiring a higher average number of iterations to do it. The CPSO-Rk run shows the ﬁrst time that the new Topology has led to a worse result, however on average, there is still a net beneﬁt to the new topology due to the 16% increase in success percentage for the 15 particle run. These results are mirrored in the linked graph as in most cases the Delaunay Triangulation version of the algorithm consistently has the lower ﬁtness value of the course of each iteration.

## Rosenbrock
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Rosenbrock-Small.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Rosenbrock-small.PNG)

The results of the Rosenbrock tests are represented in the Table. The table shows that, again, PSO has one of the higher average iteration counts but is much more successful than with the Rastrigin function. It was successful for almost all of their runs which is also true for all of the other algorithms tested. For both the CPSO-S and CPSO-Sk algorithms, the Spatially Meaningful Neighbors topology leads to a higher iteration count for the 15 particle test, however leads to similar or fewer iterations when using a greater number of particles. In this test, the CPSO-R algorithm performs the worst, however is improved upon with the new topology. With the use of Spatially Meaningful Neighbors, CPSO-Rk is able to match the success rate of the PSO algorithm, however, in all cases it requires more iterations than the standard CPSO-Rk and on average more iterations than PSO. the graph shows this behaviour as again PSO is the slowest to converge while CPSO-Rk is more often hanging on local minimums and requiring a number of iterations to break out.

## Griewanck
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Griewanck-Small.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Griewanck-small.PNG)

The Griewank result in the table shows the largest boost from the Spatially Meaningful Neighbors topology yet. Once again, the PSO algorithm is the least successful, unable to get above 50% success rate while still requiring over 1200 iterations. The CPSO-S runs show both an increase and a decrease in success rate for diﬀerent particle tests. On average, however, the success rate is the same for both topologies. The CPSO-Sk and CPSO-Rk algorithms see the largest beneﬁt to the new topology here. Each test receives around a 20% boost in success rate at the cost of much higher iteration counts (an increase of around 200 each test). Looking at the linked graph, it shows that the Delaunay Triangulation version of the algorithms are consistently performing better than their standard counterparts throughout most of the run.

## Ackley
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Ackley-Small.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Ackley-small.PNG)

The Ackley test, however, sees the least change between topologies. Throughout the table, the algorithms are almost identical. Both success rates and average iteration counts see little to no change with the exception of the CPSO-Rk algorithm which displays a small decrease in success rate when using the Spatially Meaningful Neighbors topology. In the graph, the 2 versions of the algorithms tend to mirror each other and stay close to their topology counterpart.

# Discussion of Results
The Robustness metric shows how successful the swarms are at ﬁnding optimal solutions and, in comparison, the eﬀect the Spatially Meaningful Neighborhood Topology has on this success value. In most cases, we can see a positive eﬀect of utilizing spatial information in determining the movement of the particles. The trade oﬀ to this is the spatially meaningful neighbor tests tend to take more iterations before they converge on the threshold. This is an expected side eﬀect since it opts for more exploration. This trade oﬀ can range from a single extra iteration to hundreds. The beneﬁts can be seen in a number of cases, especially for the Griewanck function, there is a large boost of 10%-20% coming from the change in the neighborhood topologies. This, however is not always the case. There are a number of instances where the new topology leads to around 2% fewer successes (or one extra failure). These discrepancies can often potentially be explained by the random nature of the initial particle generation.

# Experiments
Check out the other experiments here:
- [**Experiment Configuration**](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Experiments)
- [**Experiment 2: High Dimensions**](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Experiment-2:-high-dimensions)




