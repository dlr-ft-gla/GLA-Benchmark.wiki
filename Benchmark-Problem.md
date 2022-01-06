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



## Evaluated Controller Configurations
The list *ActiveControlConfigs* defines the set of controller configurations which are evaluated. So for example:

	ActiveControlConfigs = {'Controller_Config__GLA_1';...
				'Controller_Config__GLA_2';...
				...
    			       };
												  
This list should only include configurations with active controllers; the open-loop configuration is evaluated automatically as part of the Nominal scenarios.

Note: If more than 1 configuration is listed, the evaluation is performed separately for each configuration, with a proportional increase in computational time and saved data.

## Parameter Sweeps
The parameter variations, including the discrete gust length, are defined in *sweepData*, e.g.:

	sweepData  = {'Parameter_1',     [1 2 3 4 5 ]
                  'Parameter_2',     [0.1 0.2]  };

In this example, the script will run a simulation for every possible combination of the two parameters, resulting in 10 simulations. 

## Expected Behavior
For each evaluated configuration, the script will produce a plot of the wing bending moment envelopes and print the constraint information to the console. For the default controller, the plot should look as follows:

<img src="images/WBM_Envelope_Default.png" width="500">

And the console:

	Simulating Nominal CS 25.341a discrete gust encounters: 
	Case #1/6 :	
	Elapsed time is 8.834677 seconds.
	Elapsed time is 7.100049 seconds.
	...
	Case #6/6 :
	Elapsed time is 8.076175 seconds.
	Elapsed time is 8.614541 seconds.
	Simulating Nominal CS 25.341b continuous turbulence encounters: 
	Case #1/1 :
	Elapsed time is 102.637165 seconds.
	Elapsed time is 112.088488 seconds.
	Simulating Robust CS 25.341a discrete gust encounters: 
	Case #1/324 :
	Elapsed time is 12.305110 seconds.
	...
	Case #324/324 :
	Elapsed time is 8.581730 seconds.
	Simulating Robust CS 25.341b continuous turbulence encounters: 
	Case #1/54 :
	Elapsed time is 96.788681 seconds.
	...
	Case #54/54 :
	Elapsed time is 93.597693 seconds.
	Analyzing simulation results
	Constrained variable limit values:
	Limit  |  Open-Loop  |  Nominal  |  Robust
	==========================================
	Controller_Config__FFGLA_Default
	-----------------------------------------
	HR.OSID.21.MX
	1.04e+06 | 5.22e+05 | 6.31e+05 | 9.44e+05
	-----------------------------------------
	nz
	8.21e-01 | 8.21e-01 | 5.24e-01 | 5.92e-01
	-----------------------------------------
	de
	1.00e+01 | 0.00e+00 | 2.15e+00 | 2.70e+00
	-----------------------------------------
	da_sym_in
	1.00e+01 | 0.00e+00 | 4.23e+00 | 4.79e+00
	-----------------------------------------
	da_sym_out
	1.00e+01 | 0.00e+00 | 3.91e+00 | 4.47e+00
	-----------------------------------------
	de_dot
	3.20e+01 | 0.00e+00 | 1.52e+01 | 2.11e+01
	-----------------------------------------
	da_sym_in_dot
	3.20e+01 | 0.00e+00 | 2.05e+01 | 2.59e+01
	-----------------------------------------
	da_sym_out_dot
	3.20e+01 | 0.00e+00 | 1.99e+01 | 2.55e+01
	-----------------------------------------
	Percentage of Ill Passengers
	Limit  |  Open-Loop  |  Nominal  |  Robust
	==========================================
	Controller_Config__FFGLA_Default
	-----------------------------------------
	Forward station
	3.94e+00 | 3.94e+00 | 2.87e+00 | 2.97e+00
	-----------------------------------------
	CG station
	5.45e+00 | 5.45e+00 | 3.35e+00 | 3.67e+00
	-----------------------------------------
	Aftward station
	7.40e+00 | 7.40e+00 | 4.64e+00 | 5.29e+00
	-----------------------------------------