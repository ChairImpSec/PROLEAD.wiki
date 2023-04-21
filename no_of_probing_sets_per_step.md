# Name
no_of_probing_sets_per_step

# Type
int

# Default
none

# Description
Specifies the number of probing sets per PROLEAD run. If the number of probing sets is too large to evaluate them together, we can split the probing sets into different blocks and evaluate them one after the other. This is the same as running PROLEAD multiple times but on smaller sets of probing sets. It is recommended to use a single block only for small circuits and low security orders due to the high demand for memory.

# Examples
```
% Example 

no_of_probing_sets_per_step
1000 % PROLEAD evaluates at most 1000 probing sets per step.
```