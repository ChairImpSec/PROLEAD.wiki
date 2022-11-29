### `no_of_simulations`
Specifies the total number of simulations. Hence, PROLEAD terminates after the specified number of simulations.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Total number of simulations | int | Greater than zero and factor of 64 |

```
% Example

no_of_simulations
100000000 % The test conducts 100 million simulations.
```

### `no_of_step_simulations`
Specifies the number of simulations per step. After each step, all probing sets are analyzed.
                
| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of step simulations | int | Greater than zero and factor of 64 and a divisor of `no_of_simulations` |

```
% Example

no_of_step_simulations
1000000 % The test conducts 1 million simulations per step.
```

### `no_of_step_write_results`
Specifies the number of simulations after which a detailed report is written in a file. The report contains the most leaking probes per cycle and global.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of write step simulations | int | Greater than zero and factor of 64 and a divisor of `no_of_step_simulations` |

```
% Example

no_of_step_write_results
1000000 % Every 1 million simulations a report is written.
```


## Optional Settings
Optional settings can be specified in the settings file. If an optional setting is not given in the settings file, PROLEAD runs the evaluation with default settings.

### `max_no_of_threads`
Specifies the maximum number of threads for parallel operations. A high number of threads leads to a fast evaluation that consumes more RAM.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Number of threads | int | Greater than zero | 1|

```
% Example

max_no_of_threads
16 % The maximum number of usable threads is 16.
```




### `remove_full_probing_sets`
Specifies whether probing sets should be removed after the specified number of simulations is considered.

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

### `no_of_probing_sets_per_step`
Specifies whether PROLEAD should split the probing sets into multiple blocks. This means that PROLEAD has to keep only one block in the RAM while the block is deleted at the end. It is recommended to use a single block only for small circuits and low security orders due to the high demand of storage.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Maximum number of probing sets per step | int | Greater than zero | all |

```
% Example 

no_of_probing_sets_per_step
1000 % PROLEAD evaluates at most 1000 probing sets per step.
```

### `no_of_entries_in_report`
Specifies how many of the most leaking probes are stored in the report.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Number of entries | int | Greater than zero | 10 |

```
% Example: 
no_of_entries_in_report
10 % The 10 most leaking probes are stored in the report.
```