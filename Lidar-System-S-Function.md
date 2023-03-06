# Overview
This page describes the lidar sensor simulation and wind reconstruction module. It includes the movement of the LIDAR sensor, the process of acquiring/buffering/storing measurements, and the reconstruction of the wind profile from the obtained measurements via maximum likelihood methods. As a secondary task, the code also functions as the main interface between the encompassing aircraft model and the atmospheric model by providing configurable wind outputs. It is implemented as a Simulink S-function in C++ with an extensive C++ library in the background.

# Interface

## Inputs

### Input port 1: inertial motion

This input port contains the inertial motion of the aircraft, i.e. its position and attitude as well as the corresponding derivatives. The individual elements of this 18-element array are given in the table below.

| Elements | Description | Unit |
|---|---|---|
|1-3|Geodetic position  <img src="https://render.githubusercontent.com/render/math?math=(x,y,z)^g>|m|
|4-6|Euler angles <img src="https://render.githubusercontent.com/render/math?math=\Phi,\Theta,\Psi>|rad|
|7-9|Translational speed <img src="https://render.githubusercontent.com/render/math?math=(\dot x, \dot y, \dot z)^g>in geodetic coordinates|m/s|
|10-12|Rotational rates <img src="https://render.githubusercontent.com/render/math?math=(p,q,r)_K^b>|rad/s|
|13-15|Inertial acceleration <img src="https://render.githubusercontent.com/render/math?math=(\ddot x, \ddot y, \ddot z)^g> in geodetic coordinates|m/s^2|
|16-18|Third order position derivative <img src="https://render.githubusercontent.com/render/math?math=(\dddot x, \dddot y, \dddot z)^g> in geodetic coordinates|m/s^3|

### Input port 2: lidar position and attitude w.r.t. the aircraft

This port specifies the position vector <img src="https://render.githubusercontent.com/render/math?math=(x,y,z)^b_{lidar}"> of the lidar in body axes as well as the 3 Euler-Cardan angles <img src="https://render.githubusercontent.com/render/math?math=\Phi_{lidar, wrt b}, \Theta_{lidar, wrt b}">, and <img src="https://render.githubusercontent.com/render/math?math=\Psi_{lidar, wrt b}"> describing the rotation from the body frame to the lidar sensor frame:

<img src="https://render.githubusercontent.com/render/math?math=u_2=\begin{pmatrix} x^b_{lidar} \\ y^b_{lidar} \\ z^b_{lidar} \\ \Phi_{lidar, wrt b} \\ \Theta_{lidar, wrt b} \\ \Psi_{lidar, wrt b} \\   \end{pmatrix}">

The coordinates of the lidar sensor <img src="https://render.githubusercontent.com/render/math?math=(x,y,z)^b_{lidar}"> are specified in meters while all angles are given in radians.

The quantities in this port are supposed to be constant or slowly varying. No dynamic variations are taken into account here. For instance by setting <img src="https://render.githubusercontent.com/render/math?math=\Theta_{lidar, wrt b}"> = -5*pi/180, <img src="https://render.githubusercontent.com/render/math?math=\Phi_{lidar, wrt b}"> 0 and <img src="https://render.githubusercontent.com/render/math?math=\Psi_{lidar, wrt b}">= 0, the user can specify that the sensor is mounted with a tilt angle of -5° about the aircraft's y-axis (i.e pointed slightly upwards). The scanner line of sight described in the input ports 3 and 4 is superimposed to the sensor position and attitude specified in this port.

### Input port 3: scanner mode

The scanner mode specifies in which format the line of sight direction of the lidar (input port #4) will be provided. It is defined as an unsigned integer (uint32) and must be equal to 0, 1, or 2. The interpretation of these values is given in the description of input port #4.

### Input port 4: scanner line of sight direction

This port specifies the line of sight (LOS) direction w.r.t. the aircraft body system. It must be an 6-element double array, which can be seen as three pairs of values:

<img src="images/equation_inport_4.png" width="250">

Each pair of values can represent the line of sight direction of the lidar, but only one is active at a time. The scanner mode (given in input port #3) defines which pair is used to define the line of sight direction.

_Scanner mode 0: <img src="https://render.githubusercontent.com/render/math?math=\Delta \Theta"> and <img src="https://render.githubusercontent.com/render/math?math=\Delta \Psi">_ **(Default mode)**

In this case, the line of sight is given by a deviation in elevation _<img src="https://render.githubusercontent.com/render/math?math=\Delta \Theta">_ and heading _<img src="https://render.githubusercontent.com/render/math?math=\Delta \Psi">_ w.r.t. the sensor frame <img src="https://render.githubusercontent.com/render/math?math=\mathcal{R}(O_l,\vec{x}_l,\vec{y}_l,\vec{z}_l)"> specified in inport #2. Both angles are given in radians. 

<img src="images/LOS_Mode0.png" width="300">

_Scanner mode 1: <img src="https://render.githubusercontent.com/render/math?math=\eta"> and <img src="https://render.githubusercontent.com/render/math?math=\xi">_

In this mode, the line of sight of the lidar is defined in polar coordinates via a semi-aperture angle _<img src="https://render.githubusercontent.com/render/math?math=\eta">_ and an azimuth _<img src="https://render.githubusercontent.com/render/math?math=\xi">_. Both angles are specified in radians. Note that for <img src="https://render.githubusercontent.com/render/math?math=\eta">>0, an azimuth of zero (<img src="https://render.githubusercontent.com/render/math?math=\xi">=0) corresponds to a negative <img src="https://render.githubusercontent.com/render/math?math=z"> (i.e., upwards) direction in the sensor frame. Users are free to specify negative semi-aperture angles <img src="https://render.githubusercontent.com/render/math?math=\eta">, but this is not recommended because it causes the azimuth to flip by 180°, i.e. <img src="https://render.githubusercontent.com/render/math?math=\forall \eta \neq 0, \xi(\eta) = \xi(-\eta) + \pi"> for a given coordinate.

<img src="images/LOS_Mode1.png" width="300">

_Scanner mode 2: <img src="https://render.githubusercontent.com/render/math?math=\Delta y"> and <img src="https://render.githubusercontent.com/render/math?math=\Delta z">_

In this mode, the LOS direction is given via two coordinates in the cartesian frame which describe the intersection of the LOS with a plane 1 m ahead of the sensor (in the sensor plane). Both coordinates are given in meters.

<img src="images/LOS_Mode2.png" width="300">

### Input port 5: wind estimation trigger

This signal is used to trigger a new wind estimation. It is defined as a two-element unsigned integer (uint32):

Signal 1: estimation trigger: a value of 1 triggers a new wind estimation at the corresponding major step. Anything other than "1" does not trigger a new estimation. Note that the signal is not per se restricted to {0,1}, but since an estimation is only triggered if the input signal is exactly =1, it is recommended to use zero if no estimation is desired, which essentially produces a quasi-boolean signal.

Signal 2: dummy input to specify additional estimation parameters (currently unused).

### Input port 6: atmospheric data

The atmospheric data expected by the S-function consists of a 4-element double vector:

Signal 1: static pressure <img src="https://render.githubusercontent.com/render/math?math=p"> in Pa

Signal 2: static temperature <img src="https://render.githubusercontent.com/render/math?math=T"> in K

Signal 3: density <img src="https://render.githubusercontent.com/render/math?math=\rho"> in kg/m³

Signal 4: speed of sound <img src="https://render.githubusercontent.com/render/math?math=a"> in m/s

All these values are checked in every time step to ensure they are strictly positive, and an error message is generated if this condition is violated. In the current version of the S-function (v1.4), only <img src="https://render.githubusercontent.com/render/math?math=T"> and <img src="https://render.githubusercontent.com/render/math?math=\rho"> are actually used, the others are only included to enable future changes of the lidar model without requiring an interface change.

## Parameters

The S-function has three parameters, all of which are structures with several fields. Grouping the required data in a small number of structures enables a clean interface and gives the user a clearer picture of each parameter. The main three parameters are:

1.  Atmosphere
2.  LIDAR
3.  WindReconstruction

A detailed list of the parameters and the required fields as well as their types and valid value range is specified in the table below.

In the initialization phase of the S-function, it is verified that all parameters with their required (sub-)fields are defined the workspace. If any parameter is missing, the simulation is stopped and an error message is prompted to the user. In case the value range or type is violated (e.g. if an integer variable was assigned a value of 0.5), separate error messages are generated.

| Name | Unit | Description | Type | Valid range |
|---|---|---|---|---|
|LIDAR.Geometry.N_bins   |-| Number of LOS measurements  |Integer|>0|
|LIDAR.Geometry.R_min   |m|Distance to first measurement point|Double|>0|
|LIDAR.Geometry.Delta_R   |m   |Spatial resolution (range gate length)|Double|>0|
|LIDAR.Instrument.PRF   |Hz | Pulse repetition frequency|Double|>0|
|LIDAR.Instrument.PAP  |Wm²|Power aperture product   |Double|>0|
|LIDAR.Instrument.lambda_nm   |nm |Laser wavelength   |Double|>0|
|LIDAR.Instrument.Responsitivity|A/W|Receiver responsitivity|Double|>0|
|LIDAR.Instrument.N_Average   |-| Number of samples for averaging  |Integer|>0|
|LIDAR.Instrument.UseSurrogateModel |-|0: old noise model from NACOR, 1: surrogate model   | Boolean |{0,1}|
|LIDAR.Instrument.EnableMeasurementNoise |-|Enable/disable sensor noise   |Boolean|{0,1}|
|LIDAR.Instrument.FixErrorSeed   |-|Fix random error seed for measurement noise simulation |Boolean|{0,1}|
|WindReconstruction.MaxBufferSize   |-|Max. size of the measurement buffer|Integer|>0|
|WindReconstruction.N_Nodes   |-|Number of nodes for wind estimation|Integer|>0|
|WindReconstruction.t_lead   |s |Lead time of estimation window|Double|See *Lead and lag times*|
|WindReconstruction.t_lag   |s |Lag time of estimation window|Double|See *Lead and lag times*|
|WindReconstruction.Tikhonov.alpha|- |Tikhonov regularization for the first derivative|Double|<img src="https://render.githubusercontent.com/render/math?math=\geq"> 0|
|WindReconstruction.Tikhonov.beta |- |Tikhonov regularization for the second derivative|Double|<img src="https://render.githubusercontent.com/render/math?math=\geq"> 0|
|Atmosphere.WindConfig.WindModelType|String|Type of the wind model. See specific section below.|String|See *Wind field parameter*|
|Atmosphere.WindConfig.WindModelDef |- |Wind model input definition|Double array|See *Wind field parameter*|
|Atmosphere.RequiredWindOutputs   | - |Wind output definition matrix|Double array|See *Wind field parameter*|

*Note: all strings are case insensitive*

### Lead and lag times (t_lead and t_lag) 

The lead and lag time parameters define the spatial size of the estimation window as shown below.

<img src="images/t_lead_and_t_lag.png" width="500">

The following rules have to be followed when choosing values for <img src="https://render.githubusercontent.com/render/math?math=\tau_{lead}"> and <img src="https://render.githubusercontent.com/render/math?math=\tau_{lag}">:

1.  At least one of them must be larger than zero.
2.  If one of them is negative, it must be ensured that <img src="https://render.githubusercontent.com/render/math?math=\tau_{lead} >−\tau_{lag}">.

Violating rule 1 would mean that the resulting estimation window has no spatial length, and violating rule 2 would mean that the estimation window has no spatial extent (if <img src="https://render.githubusercontent.com/render/math?math=\tau_{lead} =−\tau_{lag}">.) or that its direction is flipped (i.e., <img src="https://render.githubusercontent.com/render/math?math=x"> coordinates of each estimation window would be decreasing instead of increasing). If any of these rules are violated, the S-function generates an error message during initialization to avoid crashes or nonsensical outputs.

### Wind field parameter (Atmosphere.WindConfig)

The S-function accepts two different kinds of wind field parameters, namely "one-minus-cosine" gusts and external windfields. The type of the windfield is specified by the parameter field _Atmosphere.WindConfig.WindModelType_, and the windfield itself is defined by _Atmosphere.WindConfig.WindModelDef._

The wind field type is defined as a string and must be one of the following options:

| |String|
|---|---|
|1|'OneMinusCosineGusts'|
|2|'ExternalWindField'|
|3|'ExternalWindFieldWithEquidistantGrid'|

_One-minus-cosine gusts_

This option enables the user to specify a set of *N* of discrete *1-cos* gusts. This mode is activated by setting the _WindModelType_ string parameter to _"OneMinusCosineGusts"._ In this case, _WindModelDef_ is an <img src="https://render.githubusercontent.com/render/math?math=N \times 3"> matrix, where each row is a discrete * 1-cos* gust. Each gust (each row) is defined by its starting coordinate in geodetic space *x_start*, the gust length *H*, and the amplitude *U*:

| |1|2|3|
|---|---|---|---|
|1|<img src="https://render.githubusercontent.com/render/math?math=x_{start,1}">|<img src="https://render.githubusercontent.com/render/math?math=H_1">|<img src="https://render.githubusercontent.com/render/math?math=U_1">|
|2|<img src="https://render.githubusercontent.com/render/math?math=x_{start,2}">|<img src="https://render.githubusercontent.com/render/math?math=H_2">|<img src="https://render.githubusercontent.com/render/math?math=U_2">|
|...|...|...|...|
|N|<img src="https://render.githubusercontent.com/render/math?math=x_{start,N}">|<img src="https://render.githubusercontent.com/render/math?math=H_N">|<img src="https://render.githubusercontent.com/render/math?math=U_N">|

<img src="images/1minuscosinegust.png" width="500">
 
 _External windfields_

This option enables the user to define an arbitrary wind profile as a function of the geodetic coordinate *x*. This mode is activated by setting _WindModelType_ to "_ExternalWindfField"_ or to "_ExternalWindFieldWithEquidistantGrid"_. The definition remains the same, but in the case of an equidistant grid, the code utilizes the property of equidistant steps when reading information from the windfield, leading to a very significant performance gain. The windfield is defined (in both cases) by an <img src="https://render.githubusercontent.com/render/math?math=N \times 5"> matrix, where <img src="https://render.githubusercontent.com/render/math?math=N"> is the number of discrete points in the windfield. Each row is a discrete point in space, defined by its geodetic coordinate *x* in meters, the vertical wind speed <img src="https://render.githubusercontent.com/render/math?math=w"> (in geodetic *z* direction) in m/s, and its first/second/third derivatives <img src="https://render.githubusercontent.com/render/math?math=\dot{w}">, <img src="https://render.githubusercontent.com/render/math?math=\ddot{w}">, and <img src="https://render.githubusercontent.com/render/math?math=\dddot{w}">.

| |1|2|3|4|5|
|---|---|---|---|---|---|
|1|<img src="https://render.githubusercontent.com/render/math?math=x_1">|<img src="https://render.githubusercontent.com/render/math?math=w_1">|<img src="https://render.githubusercontent.com/render/math?math=\dot{w}_1">|<img src="https://render.githubusercontent.com/render/math?math=\ddot{w}_1">|<img src="https://render.githubusercontent.com/render/math?math=\dddot{w}_1">|
|2|<img src="https://render.githubusercontent.com/render/math?math=x_2">|<img src="https://render.githubusercontent.com/render/math?math=w_2">|<img src="https://render.githubusercontent.com/render/math?math=\dot{w}_2">|<img src="https://render.githubusercontent.com/render/math?math=\ddot{w}_2">|<img src="https://render.githubusercontent.com/render/math?math=\dddot{w}_2">|
|...|...|...|...|...|...|
|N|<img src="https://render.githubusercontent.com/render/math?math=x_N">|<img src="https://render.githubusercontent.com/render/math?math=w_N">|<img src="https://render.githubusercontent.com/render/math?math=\dot{w}_N">|<img src="https://render.githubusercontent.com/render/math?math=\ddot{w}_N">|<img src="https://render.githubusercontent.com/render/math?math=\dddot{w}_N">|

<img src="images/ExternalWindField.png" width="450">

For _ExternalWindFieldWithEquidistantGrid_, the step distances are checked in the initialization phase of the simulation. If the number of grid points is below 10000, all steps are checked individually. If there are more than 10000 grid points, only the first and last intervals (i.e., x[2]-x[1] and x[N]-x[N-1]) are checked and compared to the average length of the grid (i.e. (x[N]-x[1])/(N-1)). If all checked interval lengths are the same within a relative error of *1e-5*, the grid is accepted, otherwise the user is prompted with an error message.

### Wind output definition (RequiredWindOutputs)

Apart from simulating the lidar/wind reconstruction, the S-function also serves as the interface between the aircraft model and the wind field via the first outport of the S-function block. Since each individual aircraft simulation might require different wind outputs of the S-function, this output was made configurable via the parameter _Atmosphere.RequiredWindOutputs_. This parameter is defined as an <img src="https://render.githubusercontent.com/render/math?math=N \times 5"> matrix, where each row is an individual wind output:

Columns 1-3: x/y/z coordinate in the body-fixed frame

Column 4: axis index (1 = x axis, 2 = y axis, 3 = z axis)

Column 5: Derivative level: 0 = wind speed in m/s, 1/2/3 = first/second/third derivative of the wind speed

Example: [10,0,0,3,1] represents the first derivative of the vertical wind (z axis) 10 m ahead of the lidar.

## Outputs

### Output port 1: wind/aircraft interface

This output port acts as the interface between aircraft model and the atmospheric model included in the S-function. The structure of this output is defined by the wind output definition parameter _Atmosphere.RequiredWindOutputs_ (see above).

### Output port 2: coordinates of the estimation window

This output ports returns the x coordinates of the estimated wind nodes (in meters). Its number of elements is defined by the *WindReconstruction.N_Nodes* parameter. The values are updated only in case a new wind estimation was triggered, and the most recent values are returned until the next estimation is triggered. Before the first iteration, a vector of increasing integers (0, 1, 2, ..., *WindReconstruction.N_Nodes*-1) is returned as a dummy output.

#### Data storage

Since the values of this output are only updated when a new wind estimation was triggered, it is recommended that users synchronize potential "To workspace" blocks storing data from this output port with the wind estimation trigger to minimize storage space / RAM requirements.

### Output port 3: estimated vertical wind speed

This port contains the estimated wind speed (in m/s) at the *WindReconstruction.N_Nodes* individual nodes. Analogously to output port 2, the values are only updated when a new wind estimation is triggered, hence the same recommendations for data storage apply.

