# File Structure
The repository is divided into the following main subdirectories:
- *common_functions*: Useful functions and utilities.
- *initialization*: Initialization scripts and configuration files
- *libraries*: Models, data, and S-functions
- *workbenches*:  Subdirectories which contain all code and models specific to a certain application

# Test Scripts

To start using the benchmark, a workbench with several basic demonstrations can be found under *workbenches/Test_Scripts*.

Three scripts are provided:
- *DiscreteGust_Comparison.m*: Simulates a discrete gust encounter, and compares the open-loop response, the controlled response with perfect wind information, and the controlled response with the full hybrid simulation.
- *ContinuousTurbulence_Comparison.m*: Simulates an encounter with continuous turbulence, and compares the open-loop response, the controlled response with perfect wind information, and the controlled response with the full hybrid simulation.
- *WindFieldEstimation*: Simulates an encounter with a discrete gust, and plots the estimated wind field at several instances. 

In the *_Comparison_* scripts, the saved/plotted outputs can be modified in the *output_names* variable. Available outputs can be found in the [Model Description List](Model-Description-List).


# Benchmark Evaluation

To run the full benchmark evaluation, find the script *Run_Benchmark_Evaluation.m* under *workbenches/Benchmark_Challenge*. Running this script will produce the results for the default controller. For more details see the [Benchmark Problem](Benchmark-Problem) page.

Warning: this process may take several hours.