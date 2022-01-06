
All controllers are contained in the top-level block 'Controllers' in the Simulink model.

<img src="images/controller_block.png" width="250">

The individual controllers are commented or uncommented during initialization by a set of matlab functions (found under *initialization/CRM/FCS*):
 - *Load_Controller_and_ControllerConfigurations.m*: Defines names, Simulink block names, and init scripts of each individual controller, as well as the available configurations (i.e. combinations of simultaneously active controllers)
 - *Process_FCS_Configuration_Settings*: 'Activates' controllers required for the requested configuration
 - *Initialize_Active_Controllers*: Initializes and uncomments the 'activated' controllers and comments the rest.

## New Controllers and Configurations

To add a new controller, start by adding its subsystem in the Simulink 'Controller' block and connecting it similarly to the controllers. Define an initialization function which accepts the *CRM* struct and the controller's unique index, and outputs a single struct.

For an example of how the controller and init function can be defined, refer to the Default controller and its init function: *initialization/CRM/FCS/Init_Standard_GLA_Controller.m*

Next, add the controllers and configurations in *Load_Controller_and_ControllerConfigurations.m*.
The function defines two lists: the controller list and the configuration list. 
Each controller in the controller list is defined by three lines of code:

    db_Controllers(ii).Identifier       = 'Controller_Name';
    db_Controllers(ii).Init_Function    = 'Init_Function_Name';
    db_Controllers(ii).Block_Path       = [model_name,'/Controllers/Controller_Subsystem_Name'];
	
The *Block_Path* refers to the path to the controller's subsystem block within the SImulink model.

Once the controller has been defined, it must be inserted in a configuration. Each configuration has a unique *Identifier*, which should follow the standard format 'Controller_Config__XX'; a short description (mainly for readability and post-processing); and a list of the active controllers, *Active_Controller_Names*, which contains a list of the active controller *Identifier*s separated by semicolons. 

	db_Configurations(jj).Identifier              = 'Controller_Config__Example';
    db_Configurations(jj).Description             = 'Sample description';
    db_Configurations(jj).Active_Controller_Names = {'Controller_Name_1'; 'Controller_Name_2'};
	
## Using Controller Configurations
During a typical initialization, the model is initialized with the open-loop configuration 'Controller_Config__OL', i.e. with no active controllers.

To run simulations with a particular controller configuration, use the function *Set_ActiveControlConfiguration* (found under *common_functions/CRM*). It accepts as input the *CRM* struct, the name of the Simulink model, and the *Identifier* of the desired controller configuration, and returns the updated *CRM* struct. For example:

	CRM = Set_ActiveControlConfiguration(CRM, 'simCRM_Hybrid', 'Controller_Config__Example');
	
NB: This function will comment/uncomment controllers only in the specified SImulink model. If using more than one Simulink model at the same time, this function must be called for each model. 