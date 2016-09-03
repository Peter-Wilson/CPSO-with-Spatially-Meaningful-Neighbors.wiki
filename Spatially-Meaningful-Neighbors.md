## What is a Spatially Meaningful Topology?

![Neighborhood Topology](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/NeighborhoodTopologies.png)

Where the updates to the Spatially Random Neighborhood Topologies allowed for more time in searching the search space, the actual searching ultimately ends up being mostly random. This is due to the fact that these connections are both randomly selected and only determined once during the life cycle of the swarm. If the connections were dynamically chosen based on information within the swarm, that information could be used to better direct the collaboration between particles. In the paper ”Particle Swarm Using Spatially Meaningful Neighbors” Lane, Engelbrecht and Gain proposed using the distance between particles to determine which particle is connected to which. It was theorized that particles that are close together have a high probability to be searching the same subspace (a pocket of space that has it’s own local max/min). The proposed new Neighborhood Topology called ’Spatially Meaningful Neighbors’ uses the Delaunay Triangulation algorithm to connect all particles with the neighbors that are closest to them. Those connections then represent which particles they can talk to and draw information from. Decisions are then made to avoid or proceed in searching a space based on how the particles are moving ([See PSO](ttps://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/PSO)). This led to a more guided search and a higher success rate in their tests.


## Dynamic Connections

Just having the list of the closest neighbors for each particle isn’t in itself inherently helpful for Particle Swarm Optimization. Of this list, we now want to determine which of these particles are are ’working together’ so we can have the particles cooperate to ﬁnd a local optima. Setting up connections between these particles will allow them to communicate and share information, allowing them to more quickly converge on that optima. A particle is considered to be working with another if:

- Particle P1 is following behind Particle P2. i.e. both are heading in the same direction. This this case, we’d want to establish a directed connection so the particle in front can send information to the trailing particle
- Both Particle P1 and Particle P2 are heading towards each other but not passing each other. Here we would want to set up an undirected connection so that both particles can share information

![Working Together](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/working_together.png)

In the function above, the V1 represents the current velocity of P1 and U1to2 is the vector representing the distance from P1 to P2 after the two Particles’ next position update. Using the dot product on both these vectors allows us to determine the angle between them. If the dot product is greater than 0, we know the angle between the two vectors is less than 90 degrees. This outcome can only occur if it satisﬁes one of the two.

A caveat to this would be that we still wish to encourage local exploration. Delaunay Triangulation does not guarantee that the particles are close together. If two neighboring Particles are working together, but are still reasonably far away, having them communicate will inhibit local exploration. Therefore we need to set a threshold in which we want the particles to search within before they start communicating. The pseudocode below details the process of ﬁnding the best neighbor to communicate with.

![Pseudocode](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Pseudocode/Choosing_Best_Neighbor.PNG)


To read more on the varying topology types:
- [Neighborhood Topologies](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Neighborhood-Topologies)
- [Spatially Random](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Spatially-Random-Topologies)