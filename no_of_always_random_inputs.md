# Name
no_of_always_random_inputs

# Type
string

# Default
none

# Description
Specifies all signals that are fresh random inputs. Fresh random signals provide fresh randomness for every simulated clock cycle provided by an internal PRNG. The setting requires the number of different signal names followed by a list of signal names.

# Examples
```
% Example

no_of_always_random_inputs
2 % PROLEAD expects two fresh random inputs

      OneBitFreshRand  % One-bit input signal with name 'OneBitFreshRand'
[4:0] FiveBitFreshRand % Five-bit input signal with name 'FiveBitFreshRand'
```