# SWMM inp file generation tips
* The inp file generation method can be seen in [Manual of SWMM](https://drive.google.com/file/d/1_YI7RjWTd7yBg0Ye6NhNZPjmodK34hSE/view?usp=sharing) 
* The parameters in .inp file can be set in SWMM (the software on Windows system), you can also open the .inp file as the .txt file to change the parameters directly.
* Some important parameters:
   * The coordinates of nodes should be aligned with the coordinates of the water exchange regions on ANUGA domain.
   * The length of the links should be aligned with distances between nodes.
   * The FLOW_ROUTING should be DYNWAVE, as the coupling method is based on dynamic wave.
   * The simulation time of PySWMM is determined by (`END_DATE`, `END_TIME`) - (`START_DATE`, `START_TIME`), the simulation time should be larger or equal to the coupling time.

# Important PySWMM parameters
You can find the detailed information of PySWMM objects and functions in [pyswmm](https://pyswmm.readthedocs.io/en/stable/overview.html).  
The important parameters we have used:
* class pyswmm.links.Link(model, linkid):
   * `volume`: the total water volume in a link, unit is cubic meters if you set the unit as cubic meters in your .inp file.
* class class pyswmm.nodes.Nodes(model):    
   * `overland_depth`: the water height at a node. It drives the simulation of PySWMM, you can imagine the parameter is the water height on ANUGA domain at the corresponding region.    
   * `depth`: the water depth at a node, it may exceed the maximum node depth due to the water pressure.     
   * `surcharge_depth`, the `MAX_DEPTH` of a node in .inp file + the `surcharge_depth` = the maximum node depth, it reflects the maximum capacity of the node, if water exceeds the maximum capacity, the node will have flooding loss.     
   * `flooding`: the flooding loss of a node, the unit is cubic feet (gallon）even you have set the unit as cubic meters in your .inp file. So when you call the `flooding` at node, remember to convert it into cubic meters.     