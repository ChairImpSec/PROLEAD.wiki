# Name
multivariate_test

# Type
bool

# Default
0

# Description
Specifies whether multivariate adversaries should be considered.

# Examples
```
% Example 1: 
multivariate_test
no % The test evaluates univariate leakage.

% Example 2: 
multivariate_test
exclusive % The test evaluates multivariate leakage.

% Example 3: 
multivariate_test
yes % The test evaluates univariate and multivariate leakage.
```