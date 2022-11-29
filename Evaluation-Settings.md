To adjust the evaluation procedure different settings are available. As not all simulated clock cycles need to be evaluated, the `no_of_test_clock_cycles` setting allows the specification of clock cycles to evaluate. This means that the evaluation can consider only specific clock cycles (up to `max_clock_cycle`). Specify ranges of clock cycles by using the `-` notation.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of cycle ranges | int | Greater than zero |
| Clock cycle ranges | string | `-` syntax |

```
% Example

no_of_test_clock_cycles
3 % Specifies that three ranges of clock cycles are evaluated.

2 % First block: Clock cycle 2 is evaluated.
3-7 % Second block: Clock cycles 3,4,5,6,7 are evaluated.
9-10 % Thrid block: Clock cycles 9 and 10 are evaluated.
% In total the cycles 2,3,4,5,6,7,9,10 are considered during the leakage detection.
```

Furthermore, the positions to place probes can be restricted to avoid probes on unnecessary signals, i.e. probes on control signals. This is controlled by the `probes_include` (Specifies the wires which should be included for probing.) and `probes_exclude` (Specifies the wires which should be excluded for probing.) settings.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of wires to include | int | Greater or equals zero or `all` |
| Signal names | string | Verilog syntax |

```
% Example

probes_exclude
all

probes_include
3 % 3 wires are included, their names follow.

Intermediate % A wire with name "Intermediate" is included.
{GlitchExtendedIntermediate} % A wire with name "GlitchExtendedIntermediate" is included together with all wires that contribute to "GlitchExtendedIntermediate".
Intermediates* % All wires within the multi-bit wire "Intermediates" are included. I.e. Intermediates[0], Intermediates[1], ... .
```

```
% Example

probes_include
all

probes_exclude
3 % 3 wires are excluded, their names follow.

Intermediate % A wire with name "Intermediate" is included.
{GlitchExtendedIntermediate} % A wire with name "GlitchExtendedIntermediate" is included together with all wires that contribute to "GlitchExtendedIntermediate".
Intermediates* % All wires within the multi-bit wire "Intermediates" are included. I.e. Intermediates[0], Intermediates[1], ... .
```

In the paper, all contingency tables are built based on the intermediates. We refer to this procedure as "normal mode". While the evaluation in the normal mode leads to very accurate results, the contingency table can grow very fast and a high amount of RAM is required. To allow the evaluation even with less RAM, we allow building the contingency tables based on the hamming weight of intermediates. We refer to this procedure as " compact mode". The compact mode is less accurate compared to the normal mode while requiring less RAM. The user can select the appropriate mode with the `compact_mode` setting. It is recommended to use to evaluate large circuits at high security order in the compact mode.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Decision | string | `yes` `no` | `no`|

```
% Example 1: 
compact_distributions
no % Normal mode.

% Example 2: 
compact_distributions
yes % Compact mode.
```

To accelerate the evaluation, PROLEAD can remove probing sets that are fully covered by other probing sets. This leads to a smaller set of probing sets to evaluate. However, searching for covered probing sets is time-consuming. The user can decide to minimize the set of probing sets with the `minimize_probe_sets` setting. It is recommended to use `yes` only for small circuits and low security orders due to high complexity.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Decision | string | `yes` `no` | `no`|

```
% Example 1: 
minimize_probe_sets
no % The probing sets are not minimized and subsets of other probing sets are possible.

% Example 2: 
minimize_probe_sets
yes % The probing sets are minimized. No probing set is a subset of another set.
```

In the normal mode, the user can adjust the statistical effect size for a tradeoff between accuracy and runtime. We remark that the effect size has a direct impact on the number of required traces. Hence, a smaller effect size increases the number of required traces while capturing smaller effects. The user can adjust the effect size via the `effect_size` setting. It is recommended to use the default setting of 0.1 even for low security orders.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Effect size | double | Greater than zero | 0.1 |

```
% Example 

effect_size
0.1 % The effect size is set to 0.1.
```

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
