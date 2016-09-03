## Common Spatially Random Topologies

![Neighborhood Topology](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/NeighborhoodTopologies.png)

There are a number of Neighborhood Topologies that are currently being used and tested in the PSO community. Many of these topologies have their own pros and cons and can lead to diﬀerent or better results depending on the problem in question. These topologies are known as ’Spatially Random’ since the location of the particles at any point in the calculation has no bearing on what particles it is connected to.

### Star
The Star Topology is the most common since it is used in the standard PSO. As mentioned, Star Topology connects every particle with each other. That means the ’neighborhood best’ for every particle is the same as the ’global best’ position in the swarm. The Star Topology uses this information to quickly converge onto the optimal best without a thorough exploration of the search space.

### Ring
The Ring Topology changes the neighborhood topology by reducing the connections per particle to just two. All the particles are ultimately still connected to each other, but through multiple intermediary particles. This topology slows the transfer of information among the particles, decreasing the impact the global best has on the swarm
itself[3]. This helps to slow down the convergence of the swarm, allowing for a more thorough investigation of the search space. However, as a result, it requires a much larger number of iterations to ﬁnd an optimal solution. Additionally, the connections are often determined randomly during the initialization of the particles. As a result, the eﬀect of the topology can be dependant on the success of that initial setup.

### Von Neumann
The Von Neumann Topology expands on the Ring Topology by increasing the number of connections each particle has while still maintaining the slow information transfer rate within the network. This helps to speed up convergence while allowing
for exploration. The particles are connected in a cubic-lattice arrangement where particles are connected to particles on the left, right, above and below. This isn’t, however, determined by actual location of the particle, but often based on the index value that particle is in the Swarm array, where above and below are determined by some sort of oﬀset based on the swarm size (See Image Below). This means it does not take advantage of positioning information and the connections are not updated throughout the completion of the run

![Von Neumann](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/von_neumann.PNG)


To read more on the varying topology types:
- [Neighborhood Topologies](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Neighborhood-Topologies)
- [Closest Surrounding Neighbors](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Spatially-Meaningful-Neighbors)