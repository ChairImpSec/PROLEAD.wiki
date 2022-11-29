# Simulation Settings


## Input Sequence
The user must define a sequence of input signals to initialize the simulation. The `no_of_initial_inputs` setting specifies the number of primary inputs whose signal values will be defined by the user. Usually, the user must define any input signal except the clock (see `clock_signal_name`) and fresh random signals (see `no_of_always_random_inputs`).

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

The example above shows that every manually defined signal must be defined for every clock cycle. However, if the user does not specify `no_of_initial_inputs` only changing inputs must be defined.  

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

If the input signals should keep their value for several clock cycles this can be indicated by the `*` operator.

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
