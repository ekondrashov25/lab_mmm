# Lab: Bifurcation Analysis of Population Dispersal with External Inflow
 
**Authors:** Grekov Petr, Kondrashov Egor, Iapparova Amina
<br>
Faculty of Computer Science, HSE University
 
## Problem

Animals in a nature reserve move freely by diffusion. A breeding centre releases new animals into the reserve. The stationary density satisfies
 
$$
\Delta n + f(n) + s = 0
$$
 
with no-flux (Neumann) boundary conditions, where $s$ is the release rate.
 
The population grow according to
 
$$
f(n) = -1.16\, n(n-1)(n-2),
$$
 
and cannot cross the boundary. 
 
The lab studies how the release rate changes the stationary population patterns, in a one-dimensional reserve and in a rectangular two-dimensional reserve. It also studies how a temporary change in where animals are released can select between patterns that coexist at the same release rate.
 
## Contents
 
- `MMM_Lab-2.pdf`: the report
- `lab_MMM_organized.ipynb`: the code 
