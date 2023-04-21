# Name
maximum_clock_cycle

# Type
int

# Description
Specifies the maximum number of clock cycles to simulate before checking the end condition for the first time. If the end condition is not fulfilled, PROLEAD continues the simulation until the end condition is fulfilled.

# Examples
```
% Example

max_clock_cycle
5 % The simulator simulates the first five clock cycles and checks the `end_condition` afterwards.
```