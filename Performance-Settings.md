The evaluation with PROLEAD provides a tradeoff between accuracy, runtime, and memory usage. The following settings may improve the performance of PROLEAD in terms of runtime and memory usage. First, PROLEAD evaluates different probing sets in parallel. Hence, the user must estimate the number of available threads which can be used by PROLEAD. The number of threads is specified by the `max_no_of_threads` setting. A high number of threads leads to a fast evaluation that consumes more RAM.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Number of threads | int | Greater than zero | 1|

```
% Example

max_no_of_threads
16 % The maximum number of usable threads is 16.
```

The runtime of PROLEAD always depends on the number of simulations. A high number of simulations increases the accuracy, i.e. enables the detection of smaller effects, while decreasing the runtime. The user specifies the total number of simulations with the `no_of_simulations` setting. 

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Total number of simulations | int | Greater than zero and factor of 64 |

```
% Example

no_of_simulations
100000000 % The test conducts 100 million simulations.
```

The contingency tables are updated for every trace which allows PROLEAD to compute intermediate results after a certain number of simulations. This number of simulations per individual step is defined by the `no_of_step_simulations` setting. For each step, PROLEAD generates the required simulations, updates the probing sets, and assesses the leakage. Hence, a smaller step size leads to a slow but memory-efficient evaluation.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of step simulations | int | Greater than zero and factor of 64 and a divisor of `no_of_simulations` |

```
% Example

no_of_step_simulations
1000000 % The test conducts 1 million simulations per step.
```

Further, PROLEAD writes the results after several steps in a report file. The report contains the most leaking probes per cycle and global. Again, the user specifies after how many simulations a report file is written. The corresponding setting is `no_of_step_write_results`.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of write step simulations | int | Greater than zero and factor of 64 and a divisor of `no_of_step_simulations` |

```
% Example

no_of_step_write_results
1000000 % Every 1 million simulations a report is written.
```

To further specify the report, the `no_of_entries_in_report` defines how many of the most leaking probes are written to the report.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Number of entries | int | Greater than zero | 10 |

```
% Example: 
no_of_entries_in_report
10 % The 10 most leaking probes are stored in the report.
```

To further accelerate the evaluation in the normal mode, PROLEAD can consider only probing sets whose evaluation does not satisfy the given effect size. Hence, small probing sets are only evaluated if the required effect size is not achieved. The more simulations are considered the fewer probing sets have to be evaluated. This can be decided via the `remove_full_probing_sets` setting. 

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Decision | string | `yes` `no` | `no`|

```
% Example 1: 
remove_full_probing_sets
no % All probing sets take the complete set of simulations into account.

% Example 2: 
remove_full_probing_sets
yes % If a probing set can satisfy the required statistical power, it will be removed.
```

If the number of probing sets is too large to evaluate them together, we can split the probing sets into different blocks and evaluate them one after the other. This is the same as running PROLEAD multiple times but on smaller sets of probing sets. The `no_of_probing_sets_per_step` setting specifies the number of probing sets per block. It is recommended to use a single block only for small circuits and low security orders due to the high demand for memory.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Maximum number of probing sets per step | int | Greater than zero | all |

```
% Example 

no_of_probing_sets_per_step
1000 % PROLEAD evaluates at most 1000 probing sets per step.
```