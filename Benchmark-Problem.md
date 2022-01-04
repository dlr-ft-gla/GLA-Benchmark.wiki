The benchmark problem evaluation is controlled by the script *Run_Benchmark_Evaluation.m* under *workbenches/Benchmark_Challenge/*

The problem evaluation process can be divided as follows:
- Initialization: Definition of key parameters, e.g. controller configurations, saved model outputs
- Simulation: Gust/turbulence encounters are simulated and saved. 
	- Nominal discrete gusts
	- Nominal continuous turbulence
	- Robust discrete gusts
	- Robust continuous turbulence
- Evaluation: Simulation data is processed and evaluated against the benchmark problem. 
	- Data processing
	- Wing bending moment envelope: Result is plotted
	- Constraint evaluation: Results are printed directly to the console.

### Evaluated Controller Configurations
The list *ActiveControlConfigs* defines the set of controller configurations which are evaluated. So for example:

	ActiveControlConfigs = {'Controller_Config__GLA_1';...
					                              'Controller_Config__GLA_2';...
												  ...
    					                          };
												  
This list should only include configurations with active controllers; the open-loop configuration is evaluated automatically as part of the Nominal scenarios.

Note: If more than 1 configuration is listed, the evaluation is performed separately for each configuration, with a proportional increase in computational time and saved data.