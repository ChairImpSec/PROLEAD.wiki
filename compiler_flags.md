# Name
compiler_flags

# Type
string

# Description
If you want to use PROLEAD_SW's internal compiler you can pass the compiler flags that will be used for compilation here.
You can leave this flag empty if you compiler your source externally. 
If you encounter linker errors during compilation we recommend to add the compiler flag `--specs=nosys.specs`.

# Examples
```
% Example

compiler_flags
-march=armv7-m -O3
```