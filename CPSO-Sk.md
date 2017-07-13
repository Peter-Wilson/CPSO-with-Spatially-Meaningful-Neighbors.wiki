## What is it?

The ﬁrst variant proposed by Van den bergh and Engelbrecht is CPSO-Sk. Instead of dividing the problem dimensions into n 1-dimensional swarms, it now evenly divides the problem into k swarms (or as close to even as possible). The basis of this variant is to attempt to combine dimensions that are dependent on each other in hopes of overcoming local optima.
The rest of the algorithm is identical to CPSO-S. It optimizes those multi-dimensional swarms separately and has them converge on a local optima, ultimately combining the individual solutions as it’s ﬁnal optimization value.

### Pseudocode
![CPSO-Sk](https://github.com/Peter-Wilson/CPSO-with-Spatially-Meaningful-Neighbors/blob/master/pictures/Pseudocode/CPSO_S_k_pseudocode.PNG)


However, though this leads to a better chance of matching dependent dimensions, it still tends to get stuck in local optima. This is because the dimension split that exists in the CPSO solutions don’t exist in the actual problem. By dividing the problem into sub problems, we are fundamentally altering the initial problem. It is also unlikely that dividing the algorithm into even sections will capture all the connected values and since there is no
communication between swarms, it is impossible for the algorithm to break out of those local optima.


### Other Variants:
- [CPSO-S](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-S)
- [CPSO-Rk](https://github.com/Peter-Wilson/CPSO/wiki/CPSO-Rk)
