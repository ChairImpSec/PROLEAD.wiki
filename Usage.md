# General Usage
To execute PROLEAD with default settings, run the following command:

`./release/PROLEAD`

# Command Line Parameters

Moreover, PROLEAD can be executed with different command line parameters:

```
./release/PROLEAD [-lf/-libraryfile  ?] [-ln/-libraryname ?] [-df/-designfile ?]
                  [-mn/-modulename   ?] [-cf/-configfile  ?] [-ldf/-linkerfile ?]
                  [-rf/-resultfolder ?]
```
If a command line parameter is not specified, PROLEAD considers the default case. Note, that no design and config files are given in the PROLEAD directory. The user has to pick both files from the examples or specify them himself.

| Command Line Parameter | Description | Default Setting |
| ---------------------- | ----------- | --------------- |
| -lf/-libraryfile | Sets the specified library file as the standard library file for simulation. The library file should define the functional behavior of each cell in the netlist. Such a file is required for the simulator of PROLEAD to understand how to simulate the cells. | `library.lib` |
| -ln/-libraryname | Sets the specified library name as the standard library name. The library name identifies a unique library in the library file. This is important is multiple libraries are defined in the same library file. | `NANG45`
| -df/-designfile | Sets the specified design file as the standard design file. The design file specifies a gate-level netlist written in Verilog. Such a netlist is produced by synthesizing the circuit's behavioral description. Synthesizing can be done by using a hardware synthesizer, e.g., Design Compiler or Yosys. | `degin.v` |
| -mn/-modulename | Sets the specified module name as the standard module name. The module name specifies the name of the topmodule in the netlist. | `circuit` |
| -cf/-configfile | Sets the specified config file as the standard config file. The config file defines the evaluation settings. | `config.set` |
| -ldf/-linkerfile | Sets the specified linker file as the standard linker file. | `linker.ld` |
| -rf/-resultfolder | Sets the specified result folder as the standard result folder. All reports are stored in the result folder. | `.` |

# Evaluation Settings
The evaluation settings are specified in the settings file (usually `config.set`). We remark that some settings are mandatory for every design while other settings are optional. If a required setting is not given in the settings file, PROLEAD returns an error while missing optional settings lead to a warning and the usage of a default setting. We divide the settings into different categories: <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Simulation-Settings">Simulation Settings</a>



## Required Settings
Required settings must be given in the settings file. If a required setting is not given in the settings file, PROLEAD returns an error.



### `order_of_test`
Specifies the maximum number of standard probes per probing set, i.e., order of test.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Security order | int | Greater than zero |

```
% Example

order_of_test
1 % The test evaluates first-order probing security.
```

### `no_of_test_clock_cycles`
Specifies which clock cycles are evaluated. This means that the evaluation can consider only specific clock cycles (up to `max_clock_cycle`). Specify ranges of clock cycles by using the `-` notation.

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

### `probes_include`
Specifies the wires which should be included for probing.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of wires to include | int | Greater or equals zero or `all` |
| Signal names | string | Verilog syntax |

```
% Example

probes_include
3 % 3 wires are included, their names follow.

Intermediate % A wire with name "Intermediate" is included.
{GlitchExtendedIntermediate} % A wire with name "GlitchExtendedIntermediate" is included together with all wires that contribute to "GlitchExtendedIntermediate".
Intermediates* % All wires within the multi-bit wire "Intermediates" are included. I.e. Intermediates[0], Intermediates[1], ... .
```

### `probes_exclude`
Specifies the wires which should be excluded for probing.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of wires to exclude | int | Greater or equals zero or `all` |
| Signal names | string | Verilog syntax |

```
% Example

probes_exclude
3 % 3 wires are excluded, their names follow.

Intermediate % A wire with name "Intermediate" is included.
{GlitchExtendedIntermediate} % A wire with name "GlitchExtendedIntermediate" is included together with all wires that contribute to "GlitchExtendedIntermediate".
Intermediates* % All wires within the multi-bit wire "Intermediates" are included. I.e. Intermediates[0], Intermediates[1], ... .
```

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

### `multivariate_test`
Specifies whether PROLEAD evaluates univariate or multivariate leakage.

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

### `max_distance_multivariate`
Specifies the maximum time difference of probes inside a probing set. This means that only probing sets are considered which have a smaller maximum distance than `max_distance_multivariate`.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Maximum distance | int | Greater or equals zero | 10 |

```
% Example 

max_distance_multivariate
10 % All probing sets with a higher distance than 10 are removed.
```

### `transitional_leakage`
Specifies whether PROLEAD considers transitional leakage.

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

### `compact_distributions`
Specifies whether distributions (of probes) should be considered as compact. A compact distribution is build based on the hamming weight itermediate instead of the intermediate itself. It is recommended to use to evaluate large circuits at high security order in the compact mode.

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

### `minimize_probe_sets`
Specifies whether it should be tried to find equivalent probing sets. This means that PROLEAD removes each probing set which is fully covered by another probing set. It is recommended to use `yes` only for small circuits and low security orders due to high complexity.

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

### `effect_size`
Specifies the statistical power of the underlying test. It is recommended to use the default setting of 0.1 even for low security orders.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Effect size | double | Greater than zero | 0.1 |

```
% Example 

effect_size
0.1 % The effect size is set to 0.1.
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

### `no_of_outputs`
Specifies the number of primary output shares for the functional verification. If `no_of_outputs` is greater than zero, the `expected_output` setting must be set.

| Argument | Data Type | Requirement | Default |
| -------- | --------- | ----------- | ------- |
| Number of output shares | int | Greater or equals zero | 0 |
| Signal names of output shares | string | Verilog syntax |

```
% Example: 
no_of_outputs
3 % Specifies three output shares

[63:0] data_out1 % First 64-bit output share
[63:0] data_out2 % Second 64-bit output share
[63:0] data_out3 % Third 64-bit output share
```

### `expected_output`
Specifies the expected outputs for the given groups. If the simulation does not return the expected output, PROLEAD will throw an error.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Expected output | string | Verilog syntax |

```
% Example: 
expected_output

64'h$$$$$$$$$$$$$$$$ % The expected output of the first group is random
64'h5579C1387B228445 % The expected output of the second group is fixed
```