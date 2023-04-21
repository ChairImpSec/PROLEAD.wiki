# Name
transitional_leakage

# Type
bool

# Default
0

# Description
Specifies whether transitions should be considered during evaluation. By default, all PROLEAD evaluates adversaries under the glitch-extended probing model.

# Examples
```
% Example 1: 
transitional_leakage
no % PROLEAD considers glitches.

% Example 2: 
transitional_leakage
yes % PROLEAD considers glitches and transitions.
```