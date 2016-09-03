### What is it?
One potential solution to the local optima problem would be to randomly divide the problem into diﬀerently sized sub problems. This leads to a larger likelihood of combining dependant variables though that is entirely left up to chance. If it does successfully make those connections it can very quickly converge on the optimal solution. CPSO-Rk (also known
as Random CPSO) tackles this methodology by dividing up the problem into k randomly sized PSOs. Once the swarms are created, it functions very similar to CPSO-Sk. It solves all the swarms separately, placing them into a temporary solution vector to get the ﬁtness. Once the max number of iterations is reached, it will take the global best of each swarm and
combine them into a single solution.





### Other Variants:
- [CPSO-S](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-S)
- [CPSO-Sk](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-Sk)