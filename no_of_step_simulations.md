# Name
no_of_step_simulations

# Type
int

# Default
none

# Description
Specifies the number of simulations per step. The contingency tables are updated for every trace which allows PROLEAD to compute intermediate results after a certain number of simulations. For each step, PROLEAD generates the required simulations, updates the probing sets, and assesses the leakage. Hence, a smaller step size leads to a slow but memory-efficient evaluation.

# Examples
```
% Example

no_of_step_simulations
1000000 % The test conducts 1 million simulations per step.
```