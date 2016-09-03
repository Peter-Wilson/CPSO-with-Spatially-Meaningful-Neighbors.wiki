### What is a Neighborhood Topology?

The Neighborhood Topology of a PSO dictates how the Swarms’ individual particles are allowed to communicate with each other. This communication is the real strength of the PSO as it allows its particles to work together in solving the problem. This particle communication is achieved through the use of ’Global Best’ values. For each particle, when it is updating it’s velocity for the next iteration, it will consult the global best in its neighborhood to aid in determining it’s next move. In the standard PSO (Section 2.1.5), all particles are able to communicate with each other. This means that all particles in the swarm are ’led’ by the overall best particle in the entire swarm. This behaviour can sometimes lead to a naive
swarm that quickly converges on an ’optimal’ solution without fully exploring the entire search space of the problem. To combat this, a local PSO was proposed, which utilizes diﬀerent, more constrained, neighborhood topologies in hopes of creating a better PSO.

### Topology Types
![Neighborhood Topology](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/NeighborhoodTopologies.png)

To read more on the varying topology types:
- [Spatially Random](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Spatially-Random-Topologies)
- [Closest Surrounding Neighbors](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Spatially-Meaningful-Neighbors)
