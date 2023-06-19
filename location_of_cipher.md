# Name
location_of_cipher

# Type
string

# Description
Name of the function that calls PROLEAD_SW's `cipher` function.
This might be helpful as it gives PROLEAD_SW a hint where from where the cipher function is called. If the compiler slightly changes the function name of `cipher`, PROLEAD_SW will check if it can find similar function calls in the respective function. If so it will ask the user if it should continue, otherwise it exits.

# Examples
```
% Example

location_of_cipher
main
```