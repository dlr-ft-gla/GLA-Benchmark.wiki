 The Model Description List is the basis of model input/output and simulation data management for the Benchmark. It can be found under *initialization/CRM/Load_ModelDescriptionLists_CRM.m*; once the model has been initialized, it can usually be found in the base workspace as *model_description*.

It contains a set of cell matrices, each one corresponding to a particular set of inputs or outputs:

-   *model_description.ACT_Inputs* : Actuator inputs
-   *model_description.ACT_Outputs* : Actuator outputs
-   *model_description.AC_Inputs *: Aircraft inputs
-   *model_description.AC_Outputs* : Aircraft outputs

The only one of real interest for simulation is *model_description.AC_Outputs*.

Each row corresponds to a variable, in the same order in which they appear in the model, and each row consists of 4 columns:

| Name | Unit | Header | Description |

For example, one row in model_description.AC_Outputs might be:

| 'Theta' | 'deg' |  'Theta' | 'Pitch Angle' |

*Name* is used to uniquely identify the variable. This is used, for example, to select a subset of desired outputs from the aircraft model. First, a set of variable names (e.g. *output_names*), is defined. By using the *dl2idx.m* function, the indices mapping the variables from *output_names* onto the model description list can be found. This mapping corresponds to the model's C and D matrices as well, thus allowing the selection of the corresponding rows.

*Unit*,* Header*, and *Description* are mainly used for plotting.