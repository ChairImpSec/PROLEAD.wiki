# Name
expected_output

# Type
string

# Default
none

# Description
Specifies the expected output state for each group. In particular, the user can set an unshared output state belonging to the shared signals defined under the no_of_outputs setting. If the simulation of a particular group value does not end with the expected output of the group, PROLEAD will throw an error. This allows us to ensure that the simulation works correctly.

# Examples
```
% Example: 
expected_output

64'h$$$$$$$$$$$$$$$$ % The expected output of the first group is random
64'h5579C1387B228445 % The expected output of the second group is fixed
```