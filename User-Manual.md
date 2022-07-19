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
If a command line parameter is not specified, PROLEAD considers the default case.

| Command Line Parameter | Description | Default Setting |
| ---------------------- | ----------- | --------------- |
| -lf/-libraryfile | Sets the specified library file as the standard library file for simulation. The library file should define the functional behavior of each cell in the netlist. Such a file is required for the simulator of PROLEAD to understand how to simulate the cells. | `library.lib` |
| -ln/-libraryname | Sets the specified library name as the standard library name. The library name identifies a unique library in the library file. This is important is multiple libraries are defined in the same library file. | `NANG45`
| -df/-designfile | Sets the specified design file as the standard design file. The design file specifies a gate-level netlist written in Verilog. Such a netlist is produced by synthesizing the circuit's behavioral description. Synthesizing can be done by using a hardware synthesizer, e.g., Design Compiler or Yosys. | `degin.v` |
| -mn/-modulename | Sets the specified module name as the standard module name. The module name specifies the name of the topmodule in the netlist. | `circuit` |
| -cf/-configfile | Sets the specified config file as the standard config file. The config file defines the evaluation settings. | `config.set` |
| -ldf/-linkerfile | Sets the specified linker file as the standard linker file. | `linker.ld` |
| -rf/-resultfolder | Sets the specified result folder as the standard result folder. All reports are stored in the result folder. | `res` |

# Evaluation Settings
The evaluation settings are specified in the settings file (usually `config.set`). The following settings can be adjusted by the user:

## Required Settings
Required settings must be given in the settings file. If a required setting is not given in the settings file, PROLEAD returns an error.

### `max_no_of_threads`
Specifies the maximum number of threads for parallel operations. A high number of threads leads to a fast evaluation that consumes more RAM.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of threads | int | Greater than zero |

```
% Example

max_no_of_threads
16 % The maximum number of usable threads is 16.
```

### `no_of_groups`
Specifies the number of groups to conduct the test. Usually, we evaluate two groups in a fixed vs. fixed or fixed vs. random setting. Moreover, we assign a value to each group in Verilog syntax and denote random values with `$`.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of groups | int | Greater than one |
| Group specification | string | Verilog syntax |
```
% Example

no_of_groups
2 % Two groups are conducted for the test.

64'h0000000000000000 % The first group is assigned to a 64-bit zero vector.
64'h$$$$$$$$$$$$$$$$ % The second group is assigned to a 64-bit random vector.
```

### `clock_signal_name`
Specifies the name of the clock signal.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Clock signal name | string | none |

```
% Example

clock_signal_name
clk % The clock signal is named 'clk'.
```

### `max_clock_cycle`
Specifies the maximum number of clock cycles per run before checking the `end_condition`.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of clock cycles | int | Greater than zero |

```
% Example

max_clock_cycle
5 % The simulator simulates the first five clock cycles and checks the end_condition afterwards.
```

### `no_of_always_random_inputs`
Specifies the number of inputs which are fed randomly at every clock cycle. First, the number of fresh random inputs is given. Afterwards, the given are given in Verilog syntax.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of inputs | int | Greater or equals zero |
| Input names | string | Verilog syntax |

```
% Example

no_of_always_random_inputs
2 % PROLEAD expects two fresh random inputs

OneBitFreshRand % One-bit input signal with name 'OneBitFreshRand'
[4:0] FiveBitFreshRand % Five-bit input signal with name 'FiveBitFreshRand'
```

### `no_of_initial_inputs`
Specifies the number of inputs during the initialization.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of inputs | int | Greater than zero |

```
% Example

no_of_initial_inputs
3 % 3 inputs are initialized.
```

### `no_of_initial_clock_cycles`
Specifies the number of cycles to initiate the run. Moreover, we define an input sequence here. Signals can be assigned with constants or shares of the group value in Verilog syntax. Shares are assigned with the 'group_in' statement, i.e. group_in0 = first share, group_in1 = second share...

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of initial clock cycles | int | Greater than zero |
| Signal assignment | string | Verilog syntax |

```
% Example

no_of_initial_clock_cycles
2 % The initialization sequence takes two clock cycles.

% Assume that 'SharedInput' stores two 16-bit shares.
[15:0] SharedInput group_in0[16:0] % Set first share depending on the defined groups.
[31:16] SharedInput group_in1[16:0] % Set second share depending on the defined groups.
Reset 1'b1 % Set the reset signal to one.

% Initialize inputs to zero for the second clock cycle.
% PROLEAD keeps this input state for the rest of the simulation.
[15:0] SharedInput 16'h0000
[31:16] SharedInput 16'h0000
Reset  1'b0
```

### `end_condition`
Specifies the condition to check to terminate the simulation. PROLEAD can check if a signal reaches a specific state (e.g. done signal is high). Alternatively, PROLEAD can terminate the simulation after a specific number of clock cycles.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| End condition | string | Verilog syntax |

```
% Example 1: 
end_condition
Done 1'b1 % Stop simulation if 'Done' is set to one.

% Example 2: 
end_condition
[31:0] y 32'h89ABCE00 % Stop simulation if vector 'y' is set to 32'h89ABCE00.

% Example 3: 
end_condition
ClockCycles 100 % Stop simulation after 100 clock cycles.
```

### `end_wait_cycles`
Specifies the number of clock cycles to wait after the `end_condition`.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of wait clock cycles | int | Greater or equals zero |

```
% Example

end_wait_cycles
1 % Wait one clock cycle after the end_condition.
```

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
Specifies which clock cycles are evaluated. Specify ranges of clock cycles by using the `-` notation.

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
Specifies the total number of simulations.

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
                
The total number of step simulations should be a factor of 64 and a divisor of "no_of_simulations".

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

