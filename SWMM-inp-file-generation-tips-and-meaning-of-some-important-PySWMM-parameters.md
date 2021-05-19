# SWMM inp file generation tips
* The inp file generation method can be seen in [Manual of SWMM](https://drive.google.com/file/d/1_YI7RjWTd7yBg0Ye6NhNZPjmodK34hSE/view?usp=sharing) 
* The parameters in .inp file can be set in SWMM (the software on Windows system), you can also open the .inp file as the .txt file to change the parameters directly.
* Some important parameters:
   * The coordinates of nodes should be aligned with the coordinates of the water exchange regions on ANUGA domain.
   * The length of the links should be aligned with distances between nodes.
   * The FLOW_ROUTING should be DYNWAVE, as the coupling method is based on dynamic wave.
   * The simulation time of PySWMM is determined by (END_DATE, END_TIME) - (START_DATE, START_TIME), the simulation time should be larger or equal to the coupling time.

# Important PySWMM parameters
* <p>volume</p>