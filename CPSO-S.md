## What is it?

The original version of CPSO is called CPSO-S. Developed by Van den bergh and Engelbrecht it tackles the problem by dividing an n-dimensional problem into n 1-dimensional swarms. It solves each swarm separately and then merges them to get the ﬁtness value. It does this by creating an initial randomly generated solution and only updating the part that the current swarm is optimizing to test the ﬁtness. It will continue using this randomly generated solution throughout the algorithm to ensure the other swarms do not aﬀect the convergence of the current swarm. The rest of the algorithm is identical to the standard Particle Swarm Optimization, however on top of iterating through each particle per iteration, you also need to go through each swarm.


### Pseudocode
![CPSO-S Pseudocode](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Pseudocode/CPSO_pseudocode.PNG)

Since 1 dimensional problems are trivial to solve through Particle Swarm Optimization, separating the problem into 1-dimensional problems signiﬁcantly simpliﬁes the end goal. However, since each swarm operates almost in a vacuum, it has no idea of the values obtained by the other problems. This means if one value is dependent or aﬀected by another, there is no way of that being taken into account. This leads to the swarms getting stuck in a position that is locally optimal for each dimension but is not the global best solution to the problem.

### Other Variants:
- [CPSO-Sk](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-Sk)
- [CPSO-Rk](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-Rk)
