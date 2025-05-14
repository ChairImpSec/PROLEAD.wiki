Ready to dive in? This guide is designed for beginners and will walk you through the essential steps to get started with PROLEAD and begin evaluating your masked hardware designs.

### Requirements
* You have reviewed our papers: <a href="https://casa.rub.de/fileadmin/img/Publikationen_PDFs/2022_PROLEAD-A-Probing-Based-Hardware-Leakage-Detection-Tool_Publication_ClusterofExcellence_CASA_Bochum.pdf">PROLEAD</a> and <a href="https://tches.iacr.org/index.php/TCHES/article/view/10968/10275">PROLEAD_SW</a>.
* PROLEAD is <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Installation">installed</a>.

# Getting Help
To verify that PROLEAD was successfully installed and to view a list of available command-line options, run the following command in your terminal:
```
PROLEAD -h
```
This will display a help message with usage instructions and a summary of all supported parameters. A list of all available command line parameters is also given <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Command-Line-Parameters">here</a>.

# Hardware Evaluation
To evaluate a masked hardware design using PROLEAD, you'll need the following files:

- **Masked hardware design** – A gate-level netlist written in Verilog.  
- **Cell library** – A JSON file defining the characteristics of the logic gates used.  
- **Configuration file** – A JSON file specifying the evaluation parameters.

The sections below explain how to obtain and prepare each of these required files.

> **Note:** If you're just getting started, you can run the default example by using the simple command: `PROLEAD`  
> This will evaluate the netlist `design.v` using the cell library located at `libs/nang45.json` and the configuration file `config.json`.

## Preparing a Masked Hardware Design
Do you have a masked hardware design you'd like to analyze with PROLEAD? Great! To get started, simply <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Synthesis">synthesize</a> your design into a gate-level Verilog netlist.
We encourage you to use the synthesizer and standard-cell library of your choice. So far, PROLEAD has been successfully applied to netlists synthesized using the following configurations:

- We used the comercially available **Synopsys DC** for ASIC synthesis along with the **Nangate 45 nm** standard-cell library.  
- We used the open-source tool **Yosys** along with a custom standard-cell library to get an ASIC netlist.  
- We used the **Vivado Design Suite** from AMD with the **UltraScale** library to receive an FPGA netlist.

> **Note:** Designing masked hardware even at the behavioral level can be challenging. If you're new to hardware masking or looking to simplify the development of masked circuits, consider using <a href="https://github.com/Chair-for-Security-Engineering/AGEMA/tree/main">AGEMA</a>. With <a href="https://github.com/Chair-for-Security-Engineering/AGEMA/tree/main">AGEMA</a>, you only need to provide your unmasked hardware design—the tool will automatically generate a masked version for you.

## Preparing a Cell Library
PROLEAD requires a custom cell library that defines the behavior of the cells used in your netlist. Accurate simulation is only possible if the library correctly specifies all cell functionalities. Fortunately, if you used one of the synthesis procedures listed above, we've already done the work for you and prepared compatible cell libraries. Depending on your synthesis setup, we recommend using one of the following libraries:

- The **nang45** library you can find <a href="https://github.com/ChairImpSec/PROLEAD/blob/main/libs/nang45.json">here</a>.  
- The **custom** library you can find <a href="https://github.com/ChairImpSec/PROLEAD/blob/main/libs/custom.json">here</a>.  
- The **xilinx_fpga** library you can find <a href="https://github.com/ChairImpSec/PROLEAD/blob/main/libs/xilinx_fpga.json">here</a>.

> **Note:** Is a specific gate required in your netlist missing from our provided libraries? Or is your preferred standard-cell library currently unsupported? We're here to help! You can request support for additional libraries by <a href="https://github.com/ChairImpSec/PROLEAD/discussions/new?category=ideas">starting a discussion</a>, or, if you prefer, <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Writing-your-own-Cell-Library">write your own cell library</a>.

## Preparing a Configuration File for Hardware
PROLEAD supports a wide range of settings that allow for precise customization of the evaluation procedure. However, we understand that introducing all of these options at once can be overwhelming for beginners. Therefore, we'll start by guiding you through the most important settings and will introduce the remaining ones as they become relevant.
All settings for PROLEAD are provided through a single JSON file. These settings are generally categorized into **performance settings**, **simulation settings**, and **analysis settings**. Additionally, a few extra settings related to hardware configuration are also required.
As a starting point, you can ask yourself the following questions to ensure you don’t miss something important:

| Question | Setting |
|:------:|:---------:|
| What's the name of the clock signal? | <a href="https://github.com/ChairImpSec/PROLEAD/wiki/clock_signal_name">clock_signal_name</a> |
| How many cycles should the design run? | <a href="https://github.com/ChairImpSec/PROLEAD/wiki/max_clock_cycle">max_clock_cycle</a> |

### Specifying Simulation Settings
To evaluate a hardware design, PROLEAD requires simulation. This necessitates specifying both the number of inputs and their specific values for the simulation. Defining an input sequence involves selecting a series of suitable (shared) input values. To demonstrate the subsequent steps, we will examine a simple first-order masked DOM-AND. Our example expects two shared intputs $a$ and $b$ with $a_{0} \oplus a_{1} = a$ and $b_{0} \oplus b_{1} = b$ and computes a shared output $c$ with $c_{0} \oplus c_{1} = c$. Further the design receives a fresh mask $r$ which must be randomly sampled every clock cycle. Below is the corresponding netlist (synthesized **Nangate 45 nm** standard-cell library) along with an example configuration file. Feel free to test this example with PROLEAD (by using the **nang45** library) and play around with its settings. It is fully executable.

> **Note:** You don't know how to execute this example? Just copy both files into the PROLEAD directory, replacing the existing ones. Then, simply type `PROLEAD` to execute. Or have a look at <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Quickstart#running-the-hardware-evaluation">running the hardware evaluation</a>.

<table>
<tr>
<th>Netlist (design.v)</th>
<th>Configuration File (config.json)</th>
</tr>
<tr>
<td>

```Verilog
module circuit (clk, a, b, c, r);
  input clk;
  input [1:0] a;
  input [1:0] b;
  input r;
  output [1:0] c;

  wire i0, i1, i2, i3, j0, j1, l0, l1; 
  AND2_X1 U0 (.A1(a[0]), .A2(b[0]), .ZN(i0));
  AND2_X1 U1 (.A1(a[0]), .A2(b[1]), .ZN(i1));
  AND2_X1 U2 (.A1(a[1]), .A2(b[0]), .ZN(i2));
  AND2_X1 U3 (.A1(a[1]), .A2(b[1]), .ZN(i3));
  XOR2_X1 U4 (.A(i1), .B(r), .Z(j0));
  XOR2_X1 U5 (.A(i2), .B(r), .Z(j1));
  DFF_X1 U6 (.D(j0), .CK(clk), .Q(l0));    
  DFF_X1 U7 (.D(j1), .CK(clk), .Q(l1));    
  XOR2_X1 U8 (.A(i0), .B(l0), .Z(c[0]));
  XOR2_X1 U9 (.A(i3), .B(l1), .Z(c[1]));
endmodule
```
</td>
<td>

```json
{
  "simulation": {
    "groups": ["2'b11", "2'b$$"],
    "number_of_clock_cycles": 3,
    "always_random_inputs": ["r"],
    "input_sequence": [
      {
        "signals": [
          {"name": "a[0]", "value": "group_in0[0]"},
          {"name": "b[0]", "value": "group_in0[1]"},
          {"name": "a[1]", "value": "group_in1[0]"},
          {"name": "b[1]", "value": "group_in1[1]"}
        ]
      }
    ]
  },
  "hardware": {
    "clock_signal_name": "clk"
  }
}
```
</td>
</tr>
</table>

First, you need to define a set of **groups**, which are bitvectors that PROLEAD uses to derive its simulation inputs. Later, PROLEAD applies statistical methods to analyze the independence between these groups. You can define as many groups as needed; however, a fixed-vs-random setup is often a good choice. In our example, we define two groups, since the circuit computes a shared version of a function with two inputs. Each group is represented as a 2-bit vector. The fixed group sets both input bits to 1, while the random group samples two new bits randomly for each simulation, indicated by the `$` symbol.

```c
"groups": [
  "2'b11", // 2'b11 is the fixed group (both bits are 1)
  "2'b$$"  // 2'b$$ is the random group (both bits are randomly sampled for each simulation)
],
```

PROLEAD randomly selects one of the defined groups for each simulation and generates input values based on the `input_sequence` setting. This setting determines how concrete values are assigned to the input signals in the netlist. As a result, all input signals, except for the clock signal and the fresh masks, must be explicitly assigned.
To generate shared input values, shared inputs are assigned using placeholder values with the syntax `group_inX[Y]`, defined as follows:

- **X** refers to the share index of the signal.
- **Y** refers to the bit index within the selected group.

```c
    "input_sequence": [
      {
        "signals": [
          {"name": "a[0]", "value": "group_in0[0]"}, // Set a[0] to the first share of the first input
          {"name": "b[0]", "value": "group_in0[1]"}, // Set b[0] to the first share of the second input
          {"name": "a[1]", "value": "group_in1[0]"}, // Set a[1] to the second share of the first input
          {"name": "b[1]", "value": "group_in1[1]"}  // Set b[1] to the second share of the second input
        ]
      }
```

> Note: This is a brief example intended to provide a basic intuition on how to assign inputs for simulation. If it’s still unclear how this example can be extended to more complex scenarios, please refer to the follow-up guide on <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Writing-Advanced-Input-Sequences">writing advanced input sequences</a>.

Finally, you can specify how many simulations PROLEAD should perform. There are three settings to specify the number of simulations:

| Setting | Meaning|
|:------:|:---------:|
| <a href="https://github.com/ChairImpSec/PROLEAD/wiki/number_of_simulations">number_of_simulations</a> | The total number of simulations PROLEAD should perform. |
| <a href="https://github.com/ChairImpSec/PROLEAD/wiki/number_of_simulations_per_step">number_of_simulations_per_step</a> | PROLEAD divides the total number of simulations into equal-sized steps. Each step runs a portion of the simulations and evaluates the side-channel resistance. After each step, an intermediate evaluation result is reported. You can specify how many simulations each step should include. |
| <a href="https://github.com/ChairImpSec/PROLEAD/wiki/number_of_simulations_per_write">number_of_simulations_per_write</a> | Once a step is completed, PROLEAD can generate an evaluation report file to provide the results to you. You can specify the frequency of these reports, such as after each step or only once after the entire evaluation is finished. |

Feel free to experiment with different settings to find what works best on your machine. Increasing the number of simulations per step will likely improve runtime performance but also increase RAM usage, and the reverse is also true. For the example above, some possible simulation counts might be the following:

```c
    "number_of_simulations": 1536000, // Perform 1536000 simulations in total
    "number_of_simulations_per_step": 128000, // Perform 128000 simulations per step. So 12 steps in total.
    "number_of_simulations_per_write": 1536000 // Write one report after all simulations.
```

### Specifying Evaluation Settings
Once you are confident that your simulations are running as intended, it's time to define the evaluation procedure. This primarily involves specifying the security guarantees to be checked. The most recent settings are listed below:

| Question | Setting |
|:------:|:---------:|
| Which security order to test? | <a href="https://github.com/ChairImpSec/PROLEAD/wiki/order">order</a> |
| Consider transitional leakage? | <a href="https://github.com/ChairImpSec/PROLEAD/wiki/transitional_leakage">transitional_leakage</a> |
| Which clock cycles shall be targeted? | <a href="https://github.com/ChairImpSec/PROLEAD/wiki/clock_cycles">clock_cycles</a> |

> **Note**: More advanced settings provide the ability to fine-tune every probe an adversary can place, along with its extensions. For detailed instructions, refer to our guide on <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Effective-Circuit-Probing:-A-Step%E2%80%90by%E2%80%90Step-Guide-to-Placement,-Extention,-and-Removal">Effective Circuit Probing: A Step‐by‐Step Guide to Placement, Extention, and Removal</a>

## Running the Hardware Evaluation
Congratulations! You have completed all the preparation steps and are now ready to evaluate your design using PROLEAD. To proceed, use the following command, which includes all the files you previously specified:

```
PROLEAD -l path/to/your/library -n your_library_name -d path/to/your/netlist -m your_topmodule_name -c path/to/your/config
```
After completing the evaluation, you may find it helpful to review the guidance on <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Quickstart#interpreting-the-results">interpreting the results</a> generated by PROLEAD.

# Software Evaluation
To evaluate a masked software using PROLEAD, you will need the following components:

- **Masked Software** – Files written C or ARM assembly or an externally compiled binary.  
- **Linker Script** – A .ld file.  
- **Configuration file** – A JSON file specifying the evaluation parameters.

The following sections explain how to obtain and prepare each of these required files.

## Implement a Custom Masked Software
You can implement your masked software using any number of source and header files written in either **C** or **ARM assembly**.

Currently, we support ARM instructions from the following instruction sets:
- **ARMv6-M**
- **ARMv7-M**
- **ARMv7E-M** (including the DSP extension)

> **Note:** Floating-point and vector instructions are **not supported** at this time.

If you're unsure which instructions fall under these categories, we recommend referring to **page 6** of the <a href="https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=0CAIQw7AJahcKEwigz5HY0b__AhUAAAAAHQAAAAAQAg&url=https%3A%2F%2Fcommunity.arm.com%2Fcfs-file%2F__key%2Ftelligent-evolution-components-attachments%2F01-2057-00-00-00-01-28-35%2FCortex_2D00_M-for-Beginners-_2D00_-2017_5F00_EN_5F00_v2.pdf&psig=AOvVaw3IWGHJpJgGOnp_nBVA6zER&ust=1686724790702084">Cortex-M for Beginners</a> guide.

## Configuring PROLEAD for your Binary

## Running the Software Evaluation

# Interpreting the Results






  
