We deeply appreciate contributions to our project. Whether it's coding, reporting bugs, suggesting features, or improving documentation – your involvement makes a significant impact. Join us in making this project better together!

# Workflow
TODO

# Coding Style
We are in the process of migrating all existing PROLEAD code to align with the Google Coding Style. To facilitate this transition, please ensure that your contributions adhere to the [Google Coding Style guidelines](https://google.github.io/styleguide/cppguide.html). Your cooperation in maintaining consistency and following the prescribed coding conventions is greatly appreciated. This effort aims to enhance the overall quality and readability of our codebase.
For autoformatting, you can use [Clang format](https://clang.llvm.org/docs/ClangFormat.html) with the provided [Clang Format File](https://github.com/ChairImpSec/PROLEAD/blob/main/.clang_format). Make sure you have Clang Format installed, if not run:

```bash
apt-get install clang-format
``` 
Then, run the following command and replace `YourSourceFile.cpp` with the actual file you want to format. The `-i` option will edit the file in place.

```bash
clang-format -i -style=file YourSourceFile.cpp
```

# Testing
TODO

# Benchmarking
TODO