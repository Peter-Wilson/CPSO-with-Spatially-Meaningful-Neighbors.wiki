## Project Introduction

Particle Swarm Optimization is a population-based computational intelligence algorithm based on a concept similar to the ﬂocking pattern of birds. It uses the power of numbers to ﬁnd an optimal solution to a problem over the course of a number of generations. This is done by randomizing potential solutions (particles) and then continuously changing them based on information already determined by the other solutions. As such, it is important that there is a way for the particles to communicate information amongst themselves. The standard form of communication is a ’follow the leader’ formation where the best solution tells the rest of the particles to follow them. As the PSO algorithm matures, diﬀerent communication methods have been introduced.

One such communication method is to have particles communicate with each other if they are searching the same subspace (pockets of ’search space’ that has it’s own optimal value that may or may not be the overall best). By more directly working together with close particles, they can more thoroughly search the entirety of that subspace. This is known as using ’Spatially Meaningful Neighbors’. To determine who should work with who, the distance between each particle needs to be calculated. This becomes a problem since calculating the distance between all particles for each iteration can be time consuming, even more so if the problem is greater than 3 dimensions. Suﬃciently high dimension problems become signiﬁcantly more complicated and less viable targets for this method and as such, it cannot be used on problems higher than 3 dimensions.

A way of solving this dimension problem would be to split the larger problem into a number of smaller problems. A variation on the standard PSO algorithm is called Co-operative PSO does exactly that. It breaks down high dimension problems into smaller problems that collaborate to solve the main problem. By using CPSO in conjunction with the ’Spatially Meaningful Neighbors’, this paper aims to bring that technique to higher dimension problems while still maintaining the subspace searching beneﬁts it oﬀers.


***

Thanks for reading!!!


--- Peter Wilson
