## Conclusion

This paper examined the work brought fourth by Lane, Engelbrecht and Gain in search of improving the PSO algorithm by utilizing positional data to intelligently decide the movement of the particle, [2] and attempts to expand the work’s reach by expanding it to new problems. In removing the initial dimensional limitation through the incorporation of cooperative swarms, this paper hopes this technique could be brought to larger more complicated problems.

The results of the study proved the beneﬁts of this technique still hold up under the use of cooperative particle swarm optimization, though potentially at a diminished rate. By separating high dimension problem into multiple smaller problems, the Delaunay Triangulation calculations required for deﬁning the distance between particles becomes signiﬁcantly more manageable and actually feasible in appropriately large problems. However, although this change signiﬁcantly decreases the overall number of calculations needed, there is still a large overhead required for this calculation. Since it needs to be calculated for every swarm on every iteration, this can dramatically slow down the run time of the application. Additionally, the beneﬁt gained from this technique is highly dependent on the problem at hand. Where some of the tests resulted in signiﬁcant success rate boosts, other problems experienced little to no gain, making the large overhead hard to justify. Ultimately, if the success of the algorithm is of higher priority than the time it takes to complete, the Spatially Meaningful Neighbor topology is certainly worth a look.


## Future Work

This paper only touches on the potential of new neighborhood topologies that can come from this general idea. Having particles be more aware of their position in relation to the rest of the swarm is ripe for improvements. Testing out a number of diﬀerent knowledge transfer techniques along with the dynamic nature of this neighborhood topology can lead to a more intelligent particle. Potentially having particles more directly communicate with the swarm as a whole would be invaluable.

Further work could also be invested in discovering a quicker, less time consuming way of determining the neighbors. The Delaunay Triangulation algorithm adds a large amount of overhead, especially for a calculation that is being repeated as often as it is. Even in lower dimension problems, the Delaunay Triangulation algorithm is the bottleneck calculation and signiﬁcantly slows down execution of the Particle Swarm Optimization.

Finally, work could also be invested in adding this technique to diﬀerent variants of the CPSO algorithm. For the purposes of the preliminary tests of this paper a number of the CPSO variants were note tested here. A potential next step could be to try it to more and see if there is a diﬀerence in the eﬀect it has on other variants, such as the mentioned CPSO-Hk algorithm.

### See Thesis for references and bibliography



