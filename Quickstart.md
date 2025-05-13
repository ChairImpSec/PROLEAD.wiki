### Requirements
* PROLEAD is <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Installation">installed</a>.

# Getting Help
To verify that PROLEAD was successfully installed and to view a list of available command-line options, run the following command in your terminal:
```
PROLEAD -h
```
This will display a help message with usage instructions and a summary of all supported parameters. A list of all available command line parameters is also given <a href="https://github.com/ChairImpSec/PROLEAD/wiki/Command-Line-Parameters">here</a>.

# Hardware Evaluation
To evaluate a masked hardware design using PROLEAD, you will need the following components:

- **Masked hardware design** – A gate-level netlist written in Verilog.  
- **Cell library** – A JSON file defining the characteristics of the logic gates used.  
- **Configuration file** – A JSON file specifying the evaluation parameters.

The following sections explain how to obtain and prepare each of these required files.

> **Note:** To get familiar with the required files, you can run the default example using the simple command: `PROLEAD`  
> This will evaluate the netlist `design.v` using the cell library located at `libs/nang45.json` and the configuration file `config.json`.

## Preparing a Masked Hardware Design

## Preparing a Cell Library

## Preparing a Configuration File for Hardware

## Running the Hardware Evaluation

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






  
