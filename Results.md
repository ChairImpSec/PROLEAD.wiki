# Console Output
PROLEAD continuously displays the current evaluation results on the console. An exemplary console output (for the evaluation of first-order security in normal mode) is given below:

```
----------------------------------------------------------------------------------------------------------------------------------
| #Standard Probes | #Extended Probes | Security Order | Distance | #Entries in Report | #Probing Sets | Maximum #Probes per Set |
----------------------------------------------------------------------------------------------------------------------------------
|               21 |               25 |              1 |       10 |                 10 |            84 |                      18 |
----------------------------------------------------------------------------------------------------------------------------------

Evaluate security under the robust probing model!
----------------------------------------------------------------------------------------------------------------------------------------
|      Elapsed Time |      Required Ram |  Processed Simulations | Probing Set with highest Information Leakage |  -log10(p) |  Status |
----------------------------------------------------------------------------------------------------------------------------------------
|         9.747594s |        4.001968GB |        1536000 / 20325 |                                   y1_n14 (2) |   1.062213 |    OKAY |
----------------------------------------------------------------------------------------------------------------------------------------
``` 

The first table gives initial information about the following evaluation procedure. This table can be helpful to guess the required evaluation time and the amount of RAM before the evaluation. Hence, the user can save time as the settings can be adjusted before the evaluation has started. All parameters in the table, which are not given in `config.set` are described below:

| Output Parameter | Description |
| ---------------- | ----------- |
| `#Standard Probes` | Gives the total number of different standard probes. Standard probes can be placed on all register inputs and primary outputs. |
| `#Extended Probes` | Gives the total number of probe extensions. More precisely, `#Extended Probes` is the sum of all probes than are probed due to a probe extension procedure. |
| `#Probing Sets` | Gives the total number of different probing sets which are considered by PROLEAD. |
| `Maximum #Probes per Set` | Gives the maximum number of probe extensions of a single probing set. Note that the maximumnumber of probes per set is only given if `no_of_probe_steps` equals one. |

The second table continuously monitors the evaluation results. Hence, the table shows information regarding the progression of different parameters. All parameters are defined below:

| Output Parameter | Description |
| ---------------- | ----------- |
| `Elapsed Time` | Specifies how much time has been required for the evaluation. |
| `Required Ram` | Specifies how much RAM PROLEAD has used so far. |
| `Processed Simulations` | Specifies how many simulations PROLEAD has processed so far. If PROLEAD evaluates in the normal mode, the number of simulations, required to achieve a predefined statistical power, is given after a backslash. For the given example, this means that PROLEAD has processed 1536000 simulations while only 20325 simulations are necessary to achieve the desired statistical power.  |
| `Probing Set with highest Information Leakage` | Gives the probing set with the highest information leakage. We show all standard probes of the set by their signal name and the corresponding clock cycle in curly brackets. For the given example, this means that a probe placed on the wire with name `y1_n14` and recording during clock cycle 2 results in the highest information leakage. |
| `-log10(p)` | Gives the smallest result of the g-test in the logarithmic domain. Hence, we print the largest `-log10(p)`-value. For the given example, this means that the largest `-log10(p)`-value is 1.062213. |
| `Status` | Gives the interpretation of the `-log10(p)` value. Usually, `Status` equals `OKAY` if `-log10(p)` is smaller than 5. This means that PROLEAD has not detected any leakage. If `-log10(p)` is larger or equal than 5, we set `Status` to `LEAKAGE` indicating that PROLEAD has detect information leakage. |

# Reports
Comming soon...