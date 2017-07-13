## What is it?
Although Particle Swarm Optimization is a very successful algorithm for solving continuous problems with reasonable dimensions, it often struggles as those dimensions increase. If the problem has a large enough number of inputs, it can be diﬃcult for the swarm to hone in on an optimal solution given the breadth of the search space size, often leading it to get stuck in local optima. This issue is often referred to as the ”curse of dimensionality” and aﬀects
most other stochastic optimization algorithms.


Much of the impetus of this problem spawns from having all the dimensions update at the same time and then calculating the ﬁtness of the function. This can result in a situation where a new solution is objectively worse for most dimensions but leads to a better ﬁtness value overall due to a better value for a single dimension. For instance, if the intention of the algorithm is to minimize the sum of the values, the position [5,5,5] will give a ﬁtness value of 15, while the position [6,1,7] returns a better value of 14 even though the ﬁrst and last dimension values are moving away from the optimal solution. This can inﬂuence the velocity to lead to the particles in the wrong direction, away from the
optimal solution.

**CPSO (or Cooperative Particle Swarm Optimization)** attempts to solve the ”curse of dimensionality” by instead dividing the  problem into multiple sub problems. This allows you to solve a subset of the dimensions separately by converting a single high dimension problem into a number of low dimension problems.With each iteration, the particles are then combined together to get a total ﬁtness value. It is important to not update all these particles before gathering the ﬁtness value as you will lead to similarly counter productive results. Diﬀerent variants of the algorithm introduce alternative ways of splitting the larger problem. An issue which arises from this separation is that it removes the dependencies of variables. For instance, if two dimensions are required to work together to improve the ﬁtness, they will be no longer able to do so directly if they are being updated with diﬀerent swarms.

## Variants
There are a number of variations the attempt to accomplish this goal in different ways. These variants are:
- [CPSO-S](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-S)
- [CPSO-Sk](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-Sk)
- [CPSO-Rk](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-Rk)
