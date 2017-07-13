# Experiment Background
The issue with the Delaunay Triangulation method for calculating Spatially Meaningful Neighbors, as originally pitched, was that the algorithm did not scale well to higher dimensions.[2] When the dimensions reached 4 or more, the process to calculate this Triangulation becomes signiﬁcantly more complex and time consuming. This excess calculation negates the beneﬁts that come from the new topology since it no longer becomes a viable option. By limiting the Delaunay Triangulation calculations to just 3-dimensions, the number of calculations required to create the triangulation drops to just O(n2), which is signiﬁcantly more manageable than the dimension dependant exponential problem it otherwise would be. In the following test, the Delaunay Triangulation method is used in conjunction with CPSO to attempt to still gain the beneﬁt of the topology while solving problems of dimension 20. The number of particles and swarms were uniformly increased with the dimension to ensure that all CPSO variants have enough particles to adequately search the search space. CPSO-S, for instance, would then need to be divided into 20 swarms so ensuring each swarm had at the very least, 2 particles was key. If the method can scale to larger dimensions, it may be a viable solution for a greater number of problem

# Results
## Rastrigin
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Rastrigin-Large.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Rastrigin-large.PNG)

By increasing the number of dimensions, as seen in the table, PSO is shown to have a harder time converging onto the threshold without a large number of particles. For all but the 100 particle test the PSO performs worse than its lower dimension counterpart despite the same particles to dimensions ratio. Of the tested algorithms, the standard PSO performed the worst. The CPSO-S algorithm performed very similarly to the smaller dimension counterpart though it did not see any beneﬁt from the use of the new topology. CPSO-Sk and CPSO-Rk, however, both saw consistent improvements in success rate when using the Spatially Meaningful Neighbors topology. This led to around a 10% increase on each test and was able to  bring the CPSO-Sk algorithm performing around the same success rate as the lower dimensions. The CPSO-Rk algorithm also struggled in higher dimensions, however, and without the new topology had similar results to the standard PSO. In the accompanying graph (linked) the struggle for the standard PSO is clear. It converges signiﬁcantly slower than the other algorithms. Additionally, it shows the Delaunay Triangulated algorithms all surpassing their counterparts at around the  1000 iteration mark.

## Rosenbrock
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Rosenbrock-Large.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Rosenbrock-large.PNG)

the Table details the results from the high-dimension Rosenbrock tests. In this case, the results are very similar to the lower dimension tests. All algorithms are able to consistently hit 100% success rate for both topologies. In this case, the standard PSO algorithm actually performs the best, requiring on average the least number of iterations to achieve the desired success rate. In this case, the new topology had either no eﬀect or in some cases a negative eﬀect. On 2 separate occasions, the new topology lowered the success rate for the test runs, while also taking similar or more iterations to achieve that. The linked graph shows the PSO is the slowest to converge but is ultimately able to pass the other algorithms to hit the threshold the quickest.

## Griewanck
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Griewanck-Large.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Griewanck-large.PNG)

The table for the Griewanck results in the high dimension test shows the largest diﬀerence compared to the 6-dimension tests. In this case, the standard PSO went from the least successful to the most, being the only algorithm to achieve a 100% success rate. All other algorithms had a drop in success rating though the beneﬁt gained from the new topology remained consistent here. All test either had similar or better results from using the Spatially Meaningful Neighbors topology though that still wasn’t enough to match the results from the previous experiment and the linked graph shows this. It demonstrates very few of the algorithms even getting close to the optimal solution, converging early and
having trouble improving.

## Ackley
![Table Rast](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Ackley-Large.PNG)

[Average Graph](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Graphs/Ackley-large.PNG)

The ﬁnal test was to optimize the Ackley function and the results are in the above table. This test remains pretty consistent to the previous experiment. Similar to the lower dimension test, the majority of the runs we successful. This time, there was a more consistent increase for the Spatially Meaningful Neighbor topology as it was more successful in hitting the threshold. It was also able to do so in very similar iterations as its counterpart. The graph shows just how successful the new topology was in this case. The CPSO-Sk algorithm without Delaunay Triangulation performed signiﬁcantly worse than version with that calculation. The other algorithms converge quickly to the threshold and are able to consistently be successful.

# Discussion of Results

After promising results in lower dimensions, tests were performed to see how well the algorithm scales to higher dimension problems. The problem set was increased from 6 dimensions to 20-dimensions to see the eﬀect this has on the algorithms ’robustness’. The results show something of a decrease in the beneﬁt from the Topology though still leading to on average better results. Part of the reason for this is the increase in particles, which led to all the variants having an adequate number to optimize the solution. The cases where it wasn’t 100% saw a small increase in eﬀectiveness but not a large enough boost the deﬁnitively conclude that it was solely due to the use of spatially meaningful neighbors. The CPSO algorithms also, in general, performed better or the same as the standard PSO algorithm. The only case where this isn't true is the Griewanck algorithm. This behaviour is expected, however, since it is known the function becomes easier to solve in higher dimensions. This means the dimension separation in CPSO negatively affects the ability to converge on the optimal solution. It must also be noted that the run-time of the Delaunay Triangulation version of the algorithms also ran exceedingly slow. This is mostly due to the number of times we are calling that Delaunay Triangulation (DT) algorithm. Since the swarm is divided in n/2 or n/3 sub swarms, each of which needs to calculate the DT with each iteration. This leads to an extra O(n∗n2) algorithm being run every iteration of the CPSO. Though it is not as time consuming as O(ndd/2e+1), especially on signiﬁcantly large dimensions, it is also not an insigniﬁcant use of resources.

# Experiments
Check out the other experiments here:
- [**Experiment Configuration**](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Experiments)
- [**Experiment 1: Low Dimensions**](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Experiment-1%3A-low-dimensions/)

