



# Model Settings
To define the underlying adversary model, the user needs to specify the security order to evaluate with the `order_of_test` setting. According to the robust-probing model this setting specifies how many probes an adversary is allowed to place.  

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Security order | int | Greater than zero |

```
% Example

order_of_test
1 % The test evaluates first-order probing security.
```

By default, all PROLEAD evaluates adversaries under the glitch-extended probing model. If the user wants to consider transitions as well, the `transitional_leakage` setting must be set to `yes`.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Decision | string | `yes` `no` | `no`|

```
% Example 1: 
transitional_leakage
no % PROLEAD considers glitches.

% Example 2: 
transitional_leakage
yes % PROLEAD considers glitches and transitions.
```

Moreover, the user can consider univariate and multivariate adversaries by adjusting the `multivariate_test` setting. 

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Decision | string | `yes` `no` `exclusive` | `no`|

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

To allow a more fine-grained multivariate analysis, the user can restrict multivariate adversaries to place probes only within a given distance of time. This distance is specified by the `max_distance_multivariate` setting. This means that only probing sets are considered which have a smaller maximum distance than `max_distance_multivariate`.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Maximum distance | int | Greater or equals zero | 10 |

```
% Example 

max_distance_multivariate
10 % All probing sets with a higher distance than 10 are removed.
```
