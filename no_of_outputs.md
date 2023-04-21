# Name
no_of_outputs

# Type
string

# Default
none

# Description
Specifies the number of primary output shares. First, the user has to define the number of output shares followed by the signal names.

# Examples
```
% Example: 
no_of_outputs
3 % Specifies three output shares

[63:0] data_out1 % First 64-bit output share
[63:0] data_out2 % Second 64-bit output share
[63:0] data_out3 % Third 64-bit output share
```