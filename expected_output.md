# Type
String Array

# Default
none - Can be specified if desired.

# Description
Specifies the expected output state for each group. In particular, the user can set an unshared output state belonging to the shared signals defined under the no_of_outputs setting. If the simulation of a particular group value does not end with the expected output of the group, PROLEAD will throw an error. This allows us to ensure that the simulation works correctly.

# Impact

# Examples

```
"simulation": {   
    "groups": [
        /* First group corresponds to a random plaintext and key */
        "256'h$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$"
        /* Second group corresponds to a fixed plaintext and key */
        "256'h328831E0435A3137F6309807A88DA2342B28AB097EAEF7CF15D2154F16A6883C",
    ],
    "output_shares": [
        /* We specify two 128 bit output shares */
        "ciphertext_s0[127:0]",
        "ciphertext_s1[127:0]"
    ],
    "expected_output": [
        /* We expect a random output for the first group */
        "128'h$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$",
        /* We expect a fixed output for the second group */
        "128'h3902DC1925DC116A8409850B1DFB9732"
    ]
}
```