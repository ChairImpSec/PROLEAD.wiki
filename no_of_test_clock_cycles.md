# Name
no_of_test_clock_cycles

# Type
int

# Default
none

# Description
Specifies the clock cycles which should be considered during evaluation. This means that the evaluation can consider only specific clock cycles. First, the user has to specify the number of different clock cycle ranges followed by the ranges.

# Examples
```
% Example

no_of_test_clock_cycles
3 % Specifies that three ranges of clock cycles are evaluated.

2 % First block: Clock cycle 2 is evaluated.
3-7 % Second block: Clock cycles 3,4,5,6,7 are evaluated.
9-10 % Thrid block: Clock cycles 9 and 10 are evaluated.
% In total the cycles 2,3,4,5,6,7,9,10 are considered during the leakage detection.
```