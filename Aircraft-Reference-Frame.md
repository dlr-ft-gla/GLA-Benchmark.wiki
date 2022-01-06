   

The inputs and outputs on this model (except the gust velocity) use a conventional flight mechanics coordinate system, including the load stations.

As illustrated below, the X-axis points forward, the Y-axis points to the right, and the Z-axis points downward. Although it is not explicitly specified, the center of the coordinate system for rigid-body movements is assumed to be at the CG (25% MAC).  
 
NB: To remain more intuitive, the gust velocity does not follow this convention; it is positive upwards

<img src="images/Reference_Frame.png" width="300">

The longitudinal flight angles are also conventional.

NB: <img src="https://render.githubusercontent.com/render/math?math=\alpha"> in the figure below is the inertial angle of attack. In the outputs, an additional aerodynamic angle of attack is available which takes into account dynamic effects at the nose of the aircraft, i.e. pitch rate and gust velocity.

<img src="images/Aircraft_Flight_Angles.png" width="300">
	
The control surfaces' deflection angles and rates are positive downwards, as in the figure below:

<img src="images/Ctrl_surf_Angles.png" width="300">