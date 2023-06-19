# Software
## Name
no_of_initial_inputs

## Type
int

string

## Default
none

## Description
Specifies the number input and their respective value. This can either be a fix value or a (shared) version of one of the groups to conduct the test

## Examples
```
% Example

no_of_initial_inputs
2 % number of inputs

%[length of input in bits] array(arr)/variable(var) input_name group_inX(for shared version of group input)/128'h00000000000000000000000000000000(fixed value)
[127:0] arr input_s1 group_in0[127:0] 
[127:0] arr input_s2 group_in1[127:0]

```

# Hardware 
## Name
no_of_initial_inputs

## Type
int

## Default
none

## Description
Specifies the number input signals for the initialization sequence.

## Examples
```
% Example

no_of_initial_inputs
4 % 4 initial inputs.
```