# PSO #

Particle Swarm Optimization (PSO) is an iterative population-based computational intelligence algorithm which finds an optimal solution for non-linear continuous problems. Computational Intelligence is a domain of study in which the patterns and behaviours of intelligent agents (such as humans or animals) are used to help solve other types of problems. Particle Swarm Optimization specifically draws from the flight patterns of birds in their search of food as well as the schooling pattern of fish. In both cases, the animals tend to follow each other from a distance which allows each to get a different vantage point. When one of the fish/birds find the best source of food (or the best place to land) they all tend to converge and head toward that point.


## Particle ##

PSO builds off this metaphor by representing the birds or fish as Particles. A Particle has a position, velocity and personal best value. It keeps track of all these values and updates them with each iteration. the position of the particle maps logically to the location of where the bird is on a map. The x,y,z,... values of the position also correlate to the input values in the problem which we are trying to optimize. The more input values (variables) the problem contains, the higher dimensions are needed to represent the problem. The initial position of the particle should be randomly generated to allow the swarm to effectively test the entire search space. If they all begin with similar solutions, it is unlikely that all potential solutions are tested which leads to a higher possibility of converging on a local minimum as opposed to the best overall value. Velocity represents the direction and speed of the Particle. It determines how you update the position after each iteration. The velocity, too is updated at the end of each iteration and is influenced by the current velocity, the personal best value (or the best combination of values found previously by the particle which is maintained by the particle) and the global best (the best value found by all the particles in the swarm). The velocity and position are updated each iteration with the following functions.

### Position Update Formula ###

xi = xi + vi


Updating the position of the particle is as simple as taking the current position and adding the current velocity to it. For multi-dimensional problems where the particles have multiple dimensions, this addition will need to be done for each dimension. In this case, the $i$ represents the index of the position.


### Velocity Update Formula ###

Vi = aplha vi + omega C1(yi - xi) + lambda C2(yi - xi)


The velocity update function has a little more to it. The new velocity is determined by a combination of it's current velocity, the distance it is from the particles personal best and the distance it is from the global best. In this case yi represents the personal best for that index and y represents the global best. The influence that each has is determined by the inertial weight (alpha), the cognitive weight (omega) and social weight(lambda respectively. These values typically add up to 1 and determine the percentage of influence they have on the new velocity. Additionally, the formula also makes use of a random component. The values C_1 and C_2 are randomly generated values in the range [0,1] that adds more randomness and aids in keeping the swarm from converging too quickly.


## Swarm ##

The Swarm is the heart that makes PSO work. It is the combination of a number of particles working in unison to solve the same problem. The Swarm needs to maintain the individual particles but it also needs to store a Global Best value. The global best is the position of the best solution found by any of the particles within the swarm. Each particle will in turn use that value to help influence the change in velocity for each iteration as seen in the velocity update formula above. This transfer of knowledge amongst the particles helps the swarm converge on the optimal solution. With each iteration, the swarm tries a number of different potential solutions and gains information to help it decide the overall best solution. The code for the swarm is relatively straight forward.

![PSO Algorithm](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Pseudocode/PSO_pseudocode.PNG)
**PSO Algorithm**

For every iteration, all the swarm needs to do is update the values of the personal best for each particle (represented by ~y) and update the global best if a new best value is found.  This is accomplished by passing the solution set into the ﬁtness function (see below) and getting a value. If you are working on a minimization problem, the smaller of the two will
become the personal best, otherwise you will take the larger value. It then needs to iterate through each particle, updating it’s velocity and position. It is important to complete the global best update before updating the velocity since the global best has an inﬂuence on the new velocity. If the global best changes during an iteration, that new global best needs to be reﬂected in the velocity update in ALL particles, not just the particles that appear afterwards.

## Fitness Function

In order to ﬁnd the best (or optimal) solution to a problem, we ﬁrst need a way to evaluate those solutions in relation to the optimization problem. The Fitness Function is responsible for taking the list of inputs that make up the solution and determining how well it ﬁts the problem. It will then return a single value that helps the swarm determine if it is a good
solution or a bad solution, ultimately helping it converge on the best value. The Fitness Function itself is the representation of the problem that we are looking to optimize and is how we tailor the Particle Swarm Optimization algorithm to solve diﬀerent problems. 

## Parameters

There are a number of diﬀerent parameters that can be altered to aﬀect the success of the algorithm. Increasing or decreasing these values can lead to diﬀerent results depending on the problem at hand. Experimentation is often required in order to get the best performance out of the algorithm.

Parameter | Description
----------|------------
**Max Iterations**|This determines how many iterations the swarm will go through in to search for the optimal solution. Increasing this value can potentially lead to better results, providing it with more time to converge onto the optimal solution, though better algorithms should require less iterations to hit this target.
**Swarm Size**|The size of the swarm determines the number of particles it employs to search for the optimal solution. Increasing this gives the swarm more information for each iteration and allows the swarm to have a higher likelyhood of ﬁnding the overall best solution
**Inertial Weight (α)**|The Inertial weight determines how much of an inﬂuence the current velocity has on future velocities. A large Inertial weight will lead to the particle carrying on in it’s current direction allowing it to better search the search space (though potentially heading oﬀ towards worse values). A low Inertial weight will allow it to converge towards the best values more quickly but may have a hard time searching the rest of the potential values
**Cognitive Weight (ω)**|The Cognitive weight notes the eﬀect the particles’ personal best solution has on its future velocity. Increasing this will keep the particle from venturing too far from this solution and only explore the neighboring space unless it leads to better results.
**Social Weight (λ)**|This is called the social weight because it determines the effect other particles have on the current particle. This is the inﬂuence the global best (or the best solution currently found by the entire swarm/neighborhood) has on the future velocity of each particle. Diﬀerent neighborhood layouts/topologies can change the eﬀect of the social communication (See [Neighborhood Topologies](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/wiki/Neighborhood-Topologies)). A low value will have the particles mostly work on their own, whereas a large social weight will have all particles converge toward the best value.



