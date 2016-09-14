# CPSO with Spatially Meaningful Neighbors

Building oﬀ of the previous work, it is clear the major downside to the use of Delaunay Triangulation spawns from its issues in higher dimensions. In the past, such issues were solved by utilizing CPSO’s ability to break the problem into a number of smaller sub problems, as seen with PSO’s ”curse of dimensionality”. Knowing that it has been known to lead to better results, it would be worth trying Delaunay Triangulation in conjunction with CPSO algorithms to see if they can both beneﬁt from each others skills to better solve problems in n-dimensions. It was stated that the tipping point for this beneﬁt is for problems greater than 3 dimensions, as such, all CPSO variations have been initialized such that no one swarm is handling more than 3 dimensions.

## Experimental Setup

To test this theory, a number of known CPSO algorithms were implemented with the added functionality of the communication via spatially signiﬁcant neighbors using the Delaunay Triangulation approach. The following algorithms were tested for this experiment:

Algorithm | Description
----------|-------------
**PSO** |For comparison’s sake, all CPSO variants will be compared to the standard PSO algorithm to ensure either of the changes lead to a meaningful beneﬁt. All the values will be identical to their CPSO counterparts.
**CPSO-S**|This variant restricts each swarm to just one dimension. It solves all dimensions dependently of each other. In problems of a single dimension, the distances are easily calculated directly instead of using the Delaunay Triangulation algorithm. This is due to Delaunay Triangulation not working for problems under 2 dimensions.
**CPSO-Sk**| Due to Delaunay Triangulation being limited to just 2 and 3 dimensions, a k needed to be selected in which the swarm is divided into 2 or 3 dimension chunks. For the purposes of this test, swarms were divided as such that each swarm solves 2 dimensions. (k = dimensions/2)
**CPSO-Rk**|The Algorithm was altered to ensure all the random swarms are selected to only be between 1 and 3 dimensions to ensure the spatially signiﬁcant neighbors algorithm works. The number of swarms is set to half that of the overall dimensions to allow for an even distribution of 1 dimension and 3 dimensional swarms.

## CPSO Configuration

The CPSO and PSO parameters were selected to match those tested in both the Delaunay Triangulation and the CPSO paper in attempt to replicate the results achieved in those experiments. As per the other experiments, the number of iterations were capped at 10,000. To keep the playing ﬁeld even, the particles allotted to each algorithm will be distributed evenly amongst each swarm. This means that each iteration for the swarm will contain the exact same number of ﬁtness calls, allowing direct comparison of the results. Each experiment was performed 50 times; the reported results are the average of the global bests after all of the 50 runs. The experiments were also repeated for each type of swarm using 15, 20,
and 25 particles for 6 dimension problems and 50,75,100 for 20 dimension problem with and without the use of spatially signiﬁcant neighbors. All variants of CPSO used the following input values:

Property | Value
---------|--------
Social Weight (λ)|1.49
Cognitive Weight (ω)|1.49
Inertial Weight (α)|starts at 1 and linearly decreases with each iteration, ultimately hitting 0 on the last iteration
Max Velocity (Vmax)| clamped to the domain of the function
Max Position (Pmax)| also clamped to the domain of the function
Particle Count | particles are evenly distributed among the swarms in the algorithm. for example, if the particle count is set to 100 and the CPSO has 10 diﬀerent swarms, each swarm will only have 10 particles to solve its particular subproblem

## Benchmark Functions
Again, in an attempt to replicate the results of the previous experiments, for comparisons sake, the same benchmark functions were selected here as were in the two previous papers. The functions which were selected are as follows:

![criteria](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Tables/Function_Criteria.PNG)

The ”Success Rate” evaluation indicates the percentage of runs that reached the end criterion and the ”Iterations to Criterion” value returns the average number of iterations it took to reach that stopping point.

The functions themselves are as follows:

Name|function
----|--------
**Rastrigin**|![Rastrigin](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Functions/Rastrigin.PNG)<br />![Rastrigin-function](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/benchmark%20functions/rastr.png)<br />The graph gives a visual representation of the fitness values intputted from the Rastrigin function based on a 2 dimensional set of inputs. As can be noted, the function has a large number of local optima throughout the search space intended to trap optimization functions in incorrectly converging in a pseudo-optimal value. The overall minimum value of the function is when all inputs are at zero (the coordinate of the origin), in which the final fitness is also 0. The graph shows the Rastrigin function then continues to increase as inputs venture away from the origin. The further away from the origin, the larger the fitness values from both the peaks and valleys of the subspace pockets. Rastrigin is a good benchmark function as it helps determine how well the optimization algorithm is able to avoid getting stuck at pseudo-optimal solutions.
**Rosenbrock**|![Rosenbrock](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Functions/Rosenbrock.PNG)<br />![Rosenbrock-function](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/benchmark%20functions/rosen.png)<br />T The Rosenbrock function takes on the shape of a valley (as can be seen in the graph). This initially seems to be easy to optimize but it is deceivingly tricky. Though locating the valley within the function is generally not to difficult for most optimization problems, the majority of the problem comes in finding the optimal value within it. The global minimum is inside a long, narrow, parabolic shaped valley and resides at the coordinate when all inputs are 1. This will return the global minimum value of 0.
**Griewanck**|![Griewanck](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Functions/Griewanck.PNG)<br />![Griewank-function](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/benchmark%20functions/griewank.png)<br />T The Griewank function follows a similar pattern as the Rastrigin function above. The graph shows that, similar to Rastrigin, it utilizes pockets of local optima to try to get the algorithm to converge on a pseudo-optima. However, the difference between the functions can be seen when looking at the scales for the graphs. Where the Rastrigin function features steep/narrow peaks, the Griewank function is much more spread out. The subspaces are larger and require the algorithm to explore more to escape the local optima. Similar to Rastrigin, the optimal solution is when the inputs are all 0 (at the origin) which returns the fitness value of 0.
**Ackley**|![Ackley](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Functions/Ackley.PNG)<br />![Ackely-function](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/benchmark%20functions/ackley.png)<br />T The Ackley function has a similar set of local optimal sub-spaces to both the Griewank and Rastrigin functions. However, the graph shows that the pockets remain flat as the coordinate move away from the origin, making it more difficult to surmise which direction to head. Unlike the other functions, Ackley has a large hole in the center of the graph that leads straight to the global best value. If the optimization function is able to find this hole, it should have no problem converging on the optimal solution, though finding the hole is not as trivial as it may seem. The optimal solution for the Ackley function is when all inputs are at 0, this will return the minimum fitness value of 0.

# Experiments

2 Experiments were conducted to prove the benefits that using a Spatially Meaningful Neighborhood Topology led to better results compared to their standard counterparts. These experiments are differentiated by the size of the problem. The first experiment tested problems of 6 dimensions and the second experiment tested larger problems of size 20. Find these experiments here:
- [**Experiment 1: Low Dimensions**](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Experiment-1:-low-dimensions)
- [**Experiment 2: High Dimensions**](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Experiment-2:-high-dimensions)