### Requirements
* You have read our <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Quickstart">Quickstart Guide</a>

# Writing your own Cell Library 
We strive to provide templates for commonly used standard cell libraries in the repository. However, if you need to evaluate a netlist synthesized with a standard cell library that is not included, you will need to create your own library description. The following guide will help you create a custom library description compatible with PROLEAD, ensuring accurate simulation of your netlist.

> **Note:** Once you've completed your custom library description and are satisfied with the results, consider submitting a <a href="https://github.com/ChairImpSec/PROLEAD/compare">pull request</a> so others can benefit from your work. The same applies if you find bugs or add missing cells to existing library descriptions.

## Specify a New Library
PROLEAD requires the library to be provided as a JSON file. To get started, copy the following code snippet into a new JSON file.

```json
{
  "libraries": [
    {
      "name": "nang45",
      "cells": [...]
    }
  ]
}
```

You can define multiple libraries within a single JSON file. The `libraries` array holds the list of these libraries. Each library is a JSON object that includes a unique identifier, `name`, and a `cells` array containing the various cells defined by the library. For example, we use the name `nang45` for our sample library. To use this library with PROLEAD, specify its name using the command-line parameter, e.g., `-n nang45`.

## Specify a new Cell
The `cells` array can contain as many gates as needed. Note that every gate instantiated in your netlist must also be defined in your library. The only exception is `assign` statements, which PROLEAD automatically converts into buffer cells. However, this requires that a buffer cell is defined in your library. Every cell is specified as a JSON object with the following parameters.

| Cell Parameter | Description |
| ---------------| ----------- |
| **name**       | Every cell needs a unique identifier for PROLEAD's internal computation. The name does not affect the cell's behavior. |
| **aliases**    | A cell with the same functionality may appear under different names in the netlist, for example, when specified with varying drive strengths. All possible identifiers for such a cell need ton be listed here. |
| **type**       | To accurately simulate a cell's functionality, you must specify its type. Valid types include `buffer`, `gate`, `relaxed_gate`, `register`, and `latch`. Typically, combinational cells are specified as `gate` and sequential cells as `register`. The types `gate` and `relaxed_gate` correspond to different evaluation models. For cells labeled as `gate`, PROLEAD applies the probe-extension procedure from the <a href="https://eprint.iacr.org/2017/711.pdf">robust probing model</a>. In contrast, cells labeled as `relaxed_gate` use the conditional probe-extension procedure defined by the <a href="https://eprint.iacr.org/2024/1277.pdf">robust but relaxed probing model</a>. |
| **timing**       | If you specify a sequential cell (type: `register`), you must indicate the clock edge on which the cell should toggle. Valid parameters are `rising_edge`, `falling_edge`, and `both`. |
| **clock**       | If you specify a sequential cell (type: `register`), it must be driven by a clock signal. This setting designates the port reserved for receiving the clock signal. |
| **inputs**     | All input ports of the cell need to be specified. |
| **outputs**    | All output ports of the cell need to be specified. |
| **equations**  | For each output port, you must define how the cell generates the corresponding output signal. This can be done by either (1) specifying a Boolean equation or (2) providing a lookup table. In both cases, a single string must be supplied for each output, listed in the same order as the output ports. |

Additionally, attributes can be defined for a cell, which is common for FPGA cells. All possible attributes must be listed in the cell specification, each with a default value that is used if the attribute is not explicitly set during cell instantiation. Note that attributes have no inherent behavior by default—their functionality must be explicitly implemented by referencing them in the `equations` array. So far, PROLEAD cannot support string-based attributes. Hence they must be entirely removed from the netlist.

### Specify Basic ASIC Cells
As an introductory example, we present the specification of two cells from the Nangate 45nm standard cell library: a combinational cell, specifically a <a href="https://www.cs.upc.edu/~jpetit/CellRouting/nangate/Front_End/Doc/Databook/Cells/HA_X1_NangateOpenCellLibrary_low_temp_low_temp.html">half adder</a>, and a sequential cell, namely a <a href="https://www.cs.upc.edu/~jpetit/CellRouting/nangate/Front_End/Doc/Databook/Cells/DFF_X1_NangateOpenCellLibrary_typical_typical.html">positive-edge-triggered D flip-flop</a>.

<table>
<tr>
<th>Half Adder Cell Specification</th>
<th>Pos. Edge Flip-Flop Cell Specification</th>
</tr>
<tr>
<td>

```json
        {
          "name": "ha",
          "aliases": ["HA_X1"],
          "type": "gate",
          "inputs": ["A", "B"],
          "outputs": ["CO", "S"],
          "equations": ["A and B", "A xor B"]
        }
```
</td>
<td>

```json
        {
          "name": "dff",
          "aliases": ["DFF_X1", "DFF_X2", "DFF_X4"],
          "type": "register",
          "timing": "rising_edge",
          "inputs": ["D", "CK"],
          "clock": "CK",
          "outputs": ["Q", "QN"],
          "equations": [
            "((not CK) and Q) or (CK and D)",
            "((not CK) and (not Q)) or (CK and (not D))"
          ]
        }
```
</td>
</tr>
</table>

### Specify Parameters for FPGA Cells
The most common use of parameters is in the description of lookup table (LUT) cells for FPGAs. To define the functionality of a LUT cell, you must use an `INIT` string instead of directly specifying a Boolean function. This `INIT` string is typically provided as an attribute for each cell instance. Consequently, the `INIT` variable must also be declared as a parameter in the cell description. For example, see the cell description of a <a href="https://docs.amd.com/r/en-US/ug974-vivado-ultrascale-libraries/LUT3\">3-input lookup table</a>.
However, parameters can also be integrated directly into Boolean functions, for instance, to invert specific input ports based on attribute values. This approach is demonstrated in the cell description of a <a href="https://docs.amd.com/r/en-US/ug974-vivado-ultrascale-libraries/FDPE\">D Flip-Flop with Clock Enable and Synchronous Reset (FDPE)</a>."

<table>
<tr>
<th>3-Input Lookup-Table Specification</th>
<th>D Flip-Flop with Clock Enable and Synch. Reset Specification</th>
</tr>
<tr>
<td>

```json
{
    "name": "LUT3",
    "aliases": ["LUT3"],
    "type": "gate",
    "parameter": [{"name": "INIT","default": "8'h00"}],
    "outputs": ["O"],
    "inputs": ["I0", "I1", "I2"],
    "equations": ["INIT[7:0]"]
}
```
</td>
<td>

```json
{
    "name": "FDRE",
    "aliases": ["FDRE"],
    "type": "register",
    "timing": "rising_edge",
    "parameter":
        [
            {"name": "INIT", "default": "1'b0"},
            {"name": "IS_C_INVERTED", "default": "1'b0"},
            {"name": "IS_D_INVERTED", "default": "1'b0"},
            {"name": "IS_R_INVERTED", "default": "1'b0"}
        ],
    "inputs": ["C", "CE", "D", "R"],
    "clock": "C",
    "outputs": ["Q"],
    "equations": 
        [
            "(not (R xor IS_R_INVERTED[0])) and (((not CE) and Q) or ((C xor IS_C_INVERTED[0]) and CE and (D xor IS_D_INVERTED[0])))"
        ]
}
```
</td>
</tr>
</table>

When an instance of such a cell appears in the netlist, PROLEAD parses the attributes set for that instance and overrides the corresponding default values defined in the cell description. If an entire parameter, such as an `INIT` string, is used to solely define an equation, PROLEAD automatically interprets it as a LUT description and converts it into a Boolean function. For any attributes not explicitly set in the instance but defined in the cell description, PROLEAD uses the specified default values.

# Optimizing PROLEAD for Lower Memory Usage 
Depending on the target design, PROLEAD can require a significant amount of memory. For example, performing a thorough evaluation as quickly as possible may demand several hundred gigabytes of RAM, this is not uncommon. However, there are various ways to reduce PROLEAD’s memory consumption by trading off memory usage for either runtime or accuracy. In the following, we provide practical tips and strategies for situations where PROLEAD exceeds your system’s memory capacity.

## Switch to the Compact Mode
The majority of PROLEAD’s memory consumption stems from large contingency tables containing numerous entries. To reduce the size of these tables, we recommend using the <a href="https://github.com/ChairImpSec/PROLEAD/wiki/compact_distributions">compact mode</a>.
In compact mode, the size of a contingency table is determined by the number of bits per observation, rather than the total number of distinct observations. This significantly reduces memory usage and improves performance. However, because multiple entries are merged in this mode, some leakages detectable in normal mode may go undetected.
A practical approach is to begin your evaluation in compact mode, and, if no potential leakages are suspected, follow up with an evaluation in normal mode using the memory-saving tips outlined below. Note that these tips are also applicable when working in compact mode.

## Focus only on Relevant Adversaries; Dismiss the Rest.
PROLEAD offers three options to restrict the evaluation to specific adversaries (probes): <a href="https://github.com/ChairImpSec/PROLEAD/wiki/probe_placement">probe_placement</a>, <a href="https://github.com/ChairImpSec/PROLEAD/wiki/extension_routes">extension_routes</a>, and <a href="https://github.com/ChairImpSec/PROLEAD/wiki/observed_extensions">observed_extensions</a>. By excluding all probes which are irrelevant for your analysis, you can significantly reduce PROLEAD’s memory consumption.

## Decompose Analysis into Distinct Runs.
High memory usage can also stem from the large number of adversaries (probing sets) that PROLEAD must analyze. To address this, you can use the <a href="https://github.com/ChairImpSec/PROLEAD/wiki/number_of_probing_sets_per_step">number_of_probing_sets_per_step</a> setting. This option limits the number of probing sets evaluated in a single run. If the total number of probing sets exceeds the specified limit, PROLEAD automatically splits them into smaller batches and evaluates each batch in separate runs. For example, if there are 1000 probing sets to analyze and the setting is configured to 100, PROLEAD will divide the task into 10 runs, each processing 100 probing sets. This can reduce memory consumption for storing probing sets by up to 90%.
The trade-off is that PROLEAD must re-run the simulation for each batch, which increases the total simulation time by a factor roughly proportional to the number of runs.

## Reduce the Number of Simulations per Step
If your target design is large, storing multiple simulations simultaneously can consume significant memory. One effective way to reduce memory usage is by lowering the <a href="https://github.com/ChairImpSec/PROLEAD/wiki/number_of_simulations_per_step">number of simulations per step</a>.
For example, halving this number will roughly halve the memory required to store simulations. The trade-off is a slightly increased overall runtime, as PROLEAD needs to perform more steps and generate more intermediate results. 




