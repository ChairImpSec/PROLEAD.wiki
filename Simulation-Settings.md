Various settings are available to adjust the simulation procedure of PROLEAD to your particular needs. To generate the simulated input values, the user defines a set of groups with the `no_of_groups` setting. For each simulation, PROLEAD randomly chooses one group and simulates the design based on the predefined group value. If a group value contains random bits, PROLEAD refreshes all random bits for each simulation. Usually, we evaluate two groups in a fixed vs. fixed or fixed vs. random setting.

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

Moreover, the user has to specify the clock signal with the `clock_signal_name` setting.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Clock signal name | string | none |

```
% Example

clock_signal_name
clk % The clock signal is named 'clk'.
```

PROLEAD stops simulating if the end condition is fulfilled (see `end_condition`). With the `max_clock_cycle` setting, the user can specify the maximum number of clock cycles to simulate before checking the end condition for the first time. If the end condition is not fulfilled, PROLEAD continues the simulation until the end condition is fulfilled.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of clock cycles | int | Greater than zero |

```
% Example

max_clock_cycle
5 % The simulator simulates the first five clock cycles and checks the `end_condition` afterwards.
```

The `end_condition` specifies a condition to terminate the simulation. PROLEAD can check if a signal reaches a specific state (e.g. done signal is high). Alternatively, PROLEAD can terminate the simulation after a specific number of clock cycles.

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

`end_wait_cycles` specifies the number of clock cycles to wait after the end condition.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of wait clock cycles | int | Greater or equals zero |

```
% Example

end_wait_cycles
1 % Wait for one clock cycle after the end_condition.
```

## Input Sequence
The user must define a sequence of input signals to initialize the simulation. For example, control signals must be properly defined to simulate the circuit correctly. The `no_of_initial_inputs` setting specifies the number of primary inputs whose signal values will be defined by the user. Usually, the user must define any input signal except the clock (see `clock_signal_name`) and fresh random signals (see `no_of_always_random_inputs`).

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of inputs | int | Greater than zero |

```
% Example

no_of_initial_inputs
3 % 3 inputs signals are manually defined by the user.
```

Afterwards, the user specifies the number of clock cycles to initiate the simulation with the `no_of_initial_clock_cycles` setting. After the initialization, all manually defined signals hold their value until the simulation ends. During initialization, the user must specify all input signals for each clock cycle. For each simulation, PROLEAD randomly selects a group and shares the full group value. To assign a share of the group value to a signal it can be assigned with the `group_in` signal while the following number denotes the share and the range of the group value. For example, `group_in0[7:0]` denotes the first share of the first eight bits of the group value.    

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of initial clock cycles | int | Greater than zero |
| Signal assignment | string | Verilog syntax |

```
% Example

no_of_initial_clock_cycles
2 % The initialization sequence takes two clock cycles.

% Assume that 'SharedInput' stores two 7-bit shares.
[7:0] SharedInput group_in0[7:0] % Set the first share depending on the defined groups.
[15:8] SharedInput group_in1[7:0] % Set the second share depending on the defined groups.
Reset 1'b1 % Set the reset signal to one.

% Initialize inputs to zero for the second clock cycle.
% PROLEAD keeps this input state for the rest of the simulation.
[7:0] SharedInput 8'h00
[15:8] SharedInput 8'h00
Reset  1'b0
```

The example above shows that every manually defined signal must be defined for every clock cycle. However, if the user does not specify `no_of_initial_inputs` only changing inputs must be defined. Here, the user must set the number of changing signals for each clock cycle individually before defining the signals. 

```
% Example

no_of_initial_clock_cycles
2 % The initialization sequence takes two clock cycles.

3
[7:0] SharedInput group_in0[7:0] % Set first share.
[15:8] SharedInput group_in1[7:0] % Set second share.
Reset 1'b1 % Set the reset signal.

1
Reset  1'b0 % Change to reset signal to zero.
% Keep the value of both shares.
```

If the input signals should keep their value for several clock cycles this can be indicated by the `*` operator and the number of clock cycles to keep the state.

```
% Example

no_of_initial_clock_cycles
6 % The initialization sequence takes two clock cycles.

5*3 % Keep this state for 5 clock cycles
[7:0] SharedInput group_in0[7:0] % Set first share.
[15:8] SharedInput group_in1[7:0] % Set second share.
Reset 1'b1 % Set the reset signal.

1
Reset  1'b0 % Change to reset signal to zero.
% Keep the value of both shares.
```

### Fresh Randomness
If the design needs fresh randomness, i.e. a certain amount of fresh randomness that changes every clock cycle, the user can specify fresh random input signals with the `no_of_always_random_inputs` setting. The fresh random inputs will be connected to an internal PRNG generating randomness for every simulated clock cycle.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Number of fresh random signals | int | Greater or equals zero |
| Signal names | string | Verilog syntax |

```
% Example

no_of_always_random_inputs
2 % PROLEAD expects two fresh random inputs

      OneBitFreshRand  % One-bit input signal with name 'OneBitFreshRand'
[4:0] FiveBitFreshRand % Five-bit input signal with name 'FiveBitFreshRand'
```

If the randomness should not change every clock cycle, the random input can be manually assigned to a random value by using the `$` operator.

```
% Example

no_of_initial_clock_cycles
3 % The initialization sequence takes two clock cycles.

1
[7:0] Randomness 8'h$$ % Assign 'randomness' with an 8-bit random value.

0 % Keep the old randomness for one clock cycle

1
[7:0] Randomness 8'h$$ % Assign 'randomness' with a fresh random value.
```

# Sanity Check
To check whether the simulation works correctly the user can check the simulated output. For this, the user has to specify the number of primary output shares for the functional verification, i.e. all shared output signals, via the `no_of_outputs` setting. If `no_of_outputs` is greater than zero, the `expected_output` setting must be defined.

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

The `expected_output` setting specifies the expected outputs for the given groups. If the simulation does not return the expected output, PROLEAD will throw an error.

| Argument | Data Type | Requirement |
| -------- | --------- | ----------- |
| Expected output | string | Verilog syntax |

```
% Example: 
expected_output

64'h$$$$$$$$$$$$$$$$ % The expected output of the first group is random
64'h5579C1387B228445 % The expected output of the second group is fixed
```
