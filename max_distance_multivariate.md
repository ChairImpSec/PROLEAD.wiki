# Name
max_distance_multivariate

# Type
int

# Default
none

# Description
Specifies the maximum time distance for multivariate adversaries to allow a more fine-grained multivariate analysis. This means that only probing sets are considered which have a smaller maximum distance than defined.

# Examples
```
% Example 

max_distance_multivariate
10 % All probing sets with a higher distance than 10 are removed.
```