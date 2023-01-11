PROLEAD's structure consists of two directories. 

1. The `inc` folder contains all header files (`.hpp`) encompassing the function declarations.
2. The `src` folder contains all source files (`.cpp`) encompassing the function definitions.

All files related to the evaluation of hardware circuits are stored in the `Hardware` subdirectories (`inc/Hardware` and `src/Hardware`) while
all files related to the evaluation of arm binaries are stored in the `Software` subdirectories (`inc/Software` and `src/Software`).
The `Util` subdirectory stores all files that declare and define generic functions used for hardware and software. 

# PROLEAD
The PROLEAD file (`src/PROLEAD.cpp`) defines the main function of PROLEAD. 




# Definitions
The Definitions files (`inc/Hardware/Definitions.hpp` and `src/Hardware/Definitions.cpp`) define all structures of PROLEAD. We list all structures below:

**OperationStruct** - Defines one operation of the circuit. <br>
**CellTypeStruct** - Defines the type of a hardware cell. <br>
**LibraryStruct** - Defines the cell library. <br>
**CellStruct** - Defines a hardware cell. <br>
**SignalStruct** - Defines a signal. <br>
**CircuitStruct** - Defines the full hardware circuit. <br>
**SettingsStruct** - Defines the evaluation settings. <br>
**ProbesStruct** - Defines a standard probe. <br>
**GlitchExtendedProbesStruct** - Defines a glitch extension. <br>
**SharedDataStruct** - Defines the shared data. <br>
**SimulationStruct** - Defines the simulation parameters. <br>
**TableEntryStruct** - Defines a distribution in form of a contingency table. <br>
**ProbePositionStruct** - Defines a probe with timing. <br>
**ProbingSetStruct** - Defines a probing set. <br>
**UniqueProbeStruct** - Defines a unique probe for the compact mode. <br>
**TestStruct** - Defines the test parameters. <br>

# Execute
The Execute files (`inc/Hardware/Execute.hpp` and `src/Hardware/Execute.cpp`) define the execution of PROLEAD based on a given set of command line parameters. These files implement the following functions:

## `Hardware::Execute`
Executes PROLEAD based on a given set of command line parameters.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>

### Return value
(none)

# Prepare
The Prepare files (`inc/Hardware/Prepare.hpp` and `src/Hardware/Prepare.cpp`) define all functions for preparation before the actual evaluation takes place. These files implement the following functions:

## `Hardware::Prepare::All`
Prepares everything for the evaluation.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\*& SharedData** - The shared data. <br>

### Return value
(none)

## `Hardware::Prepare::MakeCircuitDepth`
Computes the combinational depth (number of subsequent combaintionl gates) of all cells and signals.

### Parameters
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>


### Return value
(none)

## `Hardware::Prepare::Probes`
Places standard probes on all considered register inputs and primary outputs of the circuit.

### Parameters
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>


### Return value
(none) 

## `Hardware::Prepare::ExtendProbe`
Extends a standard probe to a glitch-extended probe.

### Parameters
**Hardware::CircuitStruct\* Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct\* Library** - The circuit library. <br>
**Hardware::SettingsStruct\* Settings** - The evaluation settings. <br>
**int MainSignalIndex** - The signal index of the standard probe. <br>
**int SignalIndex** - The signal index of the current probe extension. <br> 
**int\* Buffer_int** - The list of glitch-extensions. <br>

### Return value
(none) 

## `Hardware::Prepare::Simulation`
Prepares the simulation settings.

### Parameters
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**char\* EvaluationResultFolderName** - The name of the result directory. <br>

### Return value
(none)

## `Hardware::Prepare::SharedData`
Prepares the shared data.

### Parameters
**Hardware::CircuitStruct\* Circuit** - The hardware circuit. <br>
**Hardware::SettingsStruct\* Settings** - The evaluation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>

### Return value
(none)

# Read
The Read files (`inc/Hardware/Read.hpp` and `src/Hardware/Read.cpp`) define all functions for reading files. These files implement the following functions:

## `Hardware::Read::NonCommentFromFile`
Read from file by ignoring comments.

### Parameters
**FILE \*FileHeader** - The file to read. <br>
**char \*Str** - The parsed string. <br>
**const char \*CommentSyntax** - The comment syntax. <br>

### Return value
(none)

## `Hardware::Read::MakeFormulaForCellInLibrary`
Creates formula for a cell. 

### Parameters
**CellTypeStruct \*CellType** - The cell. <br>

### Return value
**int** - 0 = Passed, 1 = Failed. <br>

## `Hardware::Read::LibraryFile`
Read in the library file.

### Parameters
**char \*LibraryFileName** - The name of the library file. <br>
**char \*LibraryName** - The name of the library. <br>
**Hardware::LibraryStruct\* Library** - The parsed library. <br>

### Return value
(none)

## `Hardware::Read::DesignFile`
Read in the design file.

### Parameters
**char \*InputVerilogFileName** - The name of the design file. <br>
**char \*MainModuleName** - The name of the top module. <br>
**LibraryStruct\* Library** - The library. <br>
**CircuitStruct\* Circuit** - The parsed circuit. <br>

### Return value
(none)

## `Hardware::Read::SettingsFile`
Read in the settings file.

### Parameters
**char \*InputSettingsFileName** - The name of the settings file. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**CircuitStruct\* Circuit** - The parsed circuit. <br>

### Return value
(none)

# GenerateProbingSets
The GenerateProbingSets files (`inc/Hardware/GenerateProbingSets.hpp` and `src/Hardware/GenerateProbingSets.cpp`) define all functions for generating the probing sets for evaluation. These files implement the following functions:

## `Hardware::GenerateProbingSets::All`
Does the generation of all required probing sets.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::GenerateProbes`
Generates a list of all considered standard probes and a second list with all considered glitch extensions. 

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::InitializeMultivariateProbeCombinations`
Prepares the combination of probes to multivariate probing sets.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**std::vector<unsigned int>& Combination** - The combination of probes. <br>
**std::vector<bool>& CombinationBitmask** - The combination of probes as bitmask. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::InitializeUnivariateProbeCombinations`
Prepares the combination of probes to univariate probing sets.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**std::vector<unsigned int>& Combination** - The combination of probes. <br>
**std::vector<bool>& CombinationBitmask** - The combination of probes as bitmask. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::InDistance`
Checks whether a probing set satisfies the distance bounds. 

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**std::vector<unsigned int>& ProbingSet** - A single probing set. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::Extend`
Extend probing sets to glitch-extended probing sets.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::RemoveDuplicatedProbes`
Removes all duplicates (probes that occur twice or more) from the probing sets.

### Parameters
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::CoverWithOneProbingSet`
Removes a set of probing sets with one probing set.

### Parameters
**Hardware::TestStruct& Test** - The evaluation details. <br>
**unsigned int SetIndex** - The index of the probing set for removing. <br>
**unsigned int Start** - The index of the first probing set to remove. <br>
**unsigned int End** - The index of the last probing set to remove. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::RemoveCoveredProbingSets`
Removes a set of probing sets with another set of probing sets.

### Parameters
**Hardware::TestStruct& Test** - The evaluation details. <br>
**unsigned int Start** - The index of the first probing set to remove. <br>
**unsigned int End** - The index of the last probing set to remove. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::RemoveDuplicatedProbingSets`
Removes all probing sets which are fully covered by another probing set.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::Remove`
Decides whether a probing set must be removed.

### Parameters
**ProbingSetStruct& ProbingSet** - The probing set. <br>

### Return value
(none)

## `Hardware::GenerateProbingSets::InitializeCompactDistributions`
Initialize (pre-allocate) the distributions of all probing set in compact mode.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

# Simulate
The Simulate files (`inc/Hardware/Simulate.hpp` and `src/Hardware/Simulate.cpp`) define all functions for the simulation procedure. These files implement the following functions:

## `Hardware::Simulate::EvaluateOperation`
Simulates the result of a single operation.

### Parameters
**Hardware::OperationStruct Operation** - The operation to evaluate. <br>
**uint64_t \*Values** - The input state. <br>
**char Intermediate** - The intermediate state index. <br>

### Return value
(none)

## `Hardware::Simulate::All`
Simulates the whole circuit.

### Parameters
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>
**int SimulationIndex** - The simulation index. <br>
**boost::mt19937& ThreadRng** - The PRNG. <br>

### Return value
(none)

# Analyze
The Analyze files (`inc/Hardware/Analyze.hpp` and `src/Hardware/Analyze.cpp`) define the main functions for the leakage detection. These files implement the following functions:

## `Hardware::Analyze::All`
Does the whole leakage detecttion.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::Analyze::RobustProbingSecurity`
Evaluates the robust probing security of the circuit.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::Analyze::MultivariateRobustProbingSecurity`
Evaluates multivariate robust probing security.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**timespec& StartTime** - The starting time. <br>

### Return value
(none)

## `Hardware::Analyze::UnivariateRobustProbingSecurity`
Evaluates univariate robust probing security.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**timespec& StartTime** - The starting time. <br>

### Return value
(none)

## `Hardware::Analyze::RobustProbingSecurityForSomeProbingSets`
Evaluates the robust probing security based on a subset of probing sets.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>
**Hardware::CircuitStruct& Circuit** - The hardware circuit. <br>
**Hardware::LibraryStruct& Library** - The circuit library. <br>
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::ProbesStruct& Probes** - The probes. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::SharedDataStruct\* SharedData** - The shared data. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**timespec& StartTime** - The starting time. <br>
**unsigned int ProbeStepIndex** - The index of the subset of probing sets. <br>

### Return value
(none)

# Test
The Test files (`inc/Hardware/Test.hpp` and `src/Hardware/Test.cpp`) define the main functions for the statistical testing procedure. These files implement the following functions:

## `Hardware::Test::All`
Performes the statistical test procedure. 

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**char CompactDistributions** - Compact/Normal Test. <br>
**unsigned int ProbeStepSize** - Number of probing sets to consider. <br>

### Return value
(none)

## `Hardware::Test::CompactTest`
Performs the test procedure in compact mode.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::Test::CompactTableUpdate`
Updates the distributions in compact mode.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**unsigned int SimulationIndex** - The current simulation index. <br>
**std::vector<int>& TempProbeValue** - The temporary probe values. <br>

### Return value
(none)

## `Hardware::Test::NormalTest`
Performs the test procedure in normal mode.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**unsigned int ProbeStepSize** - Number of probing sets to consider. <br>

### Return value
(none)

## `Hardware::Test::NormalTableUpdate`
Updates the distributions in normal mode.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**Hardware::ProbingSetStruct& ProbingSet** - The probing set. <br>
**std::vector<Hardware::TableEntryStruct>& TableEntries** - One contingency table entry. <br>

### Return value
(none)

## `Hardware::Test::SearchKey`
Search for a specific value in a contingency table.

### Parameters
**std::vector<std::vector<unsigned char>>& Table** - The contingency table. <br>
**std::vector<unsigned char>& Entry** - The value to search. <br>
**unsigned int IgnoredEntries** - The number of ignored entries. <br>

### Return value
**int Position** - The position of the value in the table or (-1) if the value does not exist in the table. <br>

## `Hardware::Test::GTest`
Computes the g-test.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::ProbingSetStruct& ProbingSet** - The probing set. <br>
**std::vector<double> Frequency** - Precomputed frequencies of the distribution. <br>

### Return value
(none)

## `Hardware::Test::GetGValue`
Computes the g-value.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::ProbingSetStruct& ProbingSet** - The probing set. <br>
**std::vector<double> Frequency** - Precomputed frequencies of the distribution. <br>
**unsigned int TableSize** - The number of entries in the table. <br>
**unsigned int& Df** - The degree of freedom. <br>

### Return value
(none)

## `Hardware::Test::Traces`
Computes the required number of traces to achieve a particular effect size.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::ProbingSetStruct& ProbingSet** - The probing set. <br>

### Return value
(none)

# Print
The Print files (`inc/Hardware/Print.hpp` and `src/Hardware/Print.cpp`) define the all functions for printing results. These files implement the following functions:

## `Hardware::Print::Help`
Prints the manual.

### Parameters
(none)

### Return value
(none)

## `Hardware::Print::CommandLineSettings`
Prints the command line settings.

### Parameters
**CommandLineParameterStruct& Parameter** - The command line parameters. <br>

### Return value
(none) 

## `Hardware::Print::ProbeGenerationSettings`
Prints initial information before the actual evaluation takes place.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::Print::EvaluationSettings`
Prints the header for evaluation results.

### Parameters
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>

### Return value
(none)

## `Hardware::Print::MemoryConsumption`
Prints the current memory consumption.

### Parameters
(none)

### Return value
(none)

## `Hardware::Print::EvaluationResults`
Prints the results of the evaluation. 

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**double& DeletedAlpha** - The maximum p-value of an already deleted probing set. <br>
**std::string& DeletedProbingSet** - The deleted probing set. <br>
**double ElapsedTimePeriod** -  The elapsed time up to now. <br>
**unsigned int ProbeStepSize** - The number of probing sets to evaluate. <br>
**unsigned int Space** - The space to print the table. <br>


### Return value
(none)

## `Hardware::Print::Report`
Prints all reports.

### Parameters
**Hardware::SettingsStruct& Settings** - The evaluation settings. <br>
**Hardware::SimulationStruct& Simulation** - The simulation settings. <br>
**Hardware::TestStruct& Test** - The evaluation details. <br>
**unsigned int ProbeStepIndex** - Number of the probing set block. <br>
**unsigned int ProbeStepSize** - Number of considered probing sets. <br>
**unsigned int TableWidth** - The width of the table. <br>

### Return value
(none)