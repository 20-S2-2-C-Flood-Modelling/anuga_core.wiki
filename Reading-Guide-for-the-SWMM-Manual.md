# Reading Guide for the SWMM Manual

## Get the Manual

This reading guide is based on version 5.1 of the SWMM Manual, which is available [here](https://www.epa.gov/sites/production/files/2019-02/documents/epaswmm5_1_manual_master_8-2-15.pdf).

## Chapters

### Chapter 1: Introduction

You can skip this.

### Chapter 2: Quick Start Tutorial

This chapter guides you through a few simple examples. If you want some completed files to work with, they are [here](https://drive.google.com/drive/folders/1XWuCjAJBZWG2xn1uWypxzrDbe0gCamX1). If you are confused by the terminology, go to chapter 3. Chapter 3 is important for this project, but you can skip chapter 2.

### Chapter 3: SWMM's Conceptual Model

This chapter describes the objects and operational parameters SWMM uses to model a drainage system. Most of it is not relevant to our project. The parts that are are highlighted below.

 * 3.2 defines the objects modelled by SWMM. Most of them are not useful for our project. The ones that are useful are: Node (3.2.3, 3.2.4, 3.2.5), and Conduit (3.2.7). Subcatchments will be replaced by ANUGA and their results directly fed into nodes.
 * 3.3 is mostly not useful. The biggest exception is 3.3.6 (External Inflows). In addition, 3.3.7 (Control Rules), and 3.3.12 (Time Series) may be useful. We do not have to care about any LID Controls (3.3.14).
 * 3.4.5 is about the calculation methods used in SWMM, and is important to know.
 * 3.4.6 (Ponding and Pressurization) explains how surcharges are modelled in SWMM. We want to represent the surface overflow system explicitly using ANUGA, but this means we need to find out how to get that data and transmit it to ANUGA.

### Chapter 4: SWMM's Main Window

You can skip this.

### Chapter 5: Working with projects

This section describes the project file, how to work with it, and changing its default properties. It uses the GUI. There is more detail about the raw file structure in Appendix D. The only part of this chapter that is useful to our project is 5.4 (bottom of p.97 onwards), which contains more information on Node and Conduit properties, including the Node Ponded Area.

### Chapter 6: Working with objects

This is also a guide to the GUI, and can be better understood by reading Chapter 3 and Appendix D.

### Chapter 7: Working with the map

This is also a guide to the GUI. You can skip this.

### Chapter 8: Running a Simulation

This chapter is about how to specify how the simulation is run. 8.1 is the most useful subsection.

 * 8.1.1 (General Options)
 * 8.1.3 (Time Step Options)
 * 8.1.4 (Dynamic Wave Options)
 * 8.1.5 (File Options) shows how to set an interface file, including an input file to use (they show a HOTSTART file for their example).

8.2 is about reporting options and may be useful to know.

### Chapter 9: Viewing Results

Under 9.2 (Viewing Summary Results) there is a variable Node Flooding, which has variable "Total flood volume" (p. 139). In PySWMM, you can access this using the `statistics` function of the `Node` class, and look at the index `flooding_volume` of the returned dictionary.

On the same page in 9.2, there is also a variable Node Depth. We can set this with `initial_depth` in PySWMM's `Node` class, and get the depth at each time step with `depth`. `surcharge_depth` may also be worth looking at.

9.3 (Time Series Results) will be very useful. It contains a description of the Node Variable "surface flooding", which is the excess overflow when the node is at full depth, in flow units. In PySWMM, this is accessed with the `flooding` function of the `Node` class.

### Chapter 10: Printing and Copying

You can skip this.

### Chapter 11: Files used by SWMM

The important parts are:

 * 11.1 (Project Files)
 * 11.2 (Report and Output Files)
 * 11.5 (Calibration Files)
 * 11.6 (Time Series Files)
 * 11.7 (Interface Files).

### Chapter 12: Using Add-In Tools

You can skip this.

### Appendix A, B, C

 * A10 (Culvert Code Numbers)
 * B3 (Junction Properties)
 * B4 (Outfall Properties)
 * B5 (Flow Divider Properties)
 * B7 (Conduit Properties)
 * B9 (Orifice Properties)
 * B11 (Outlet Properties)
 * C4 (Cross-Section Editor)
 * C9 (Inflows Editor)
 * C19 (Time Series Editor)

### Appendix D

 * D2 (Input File Format)
     * Section: [OPTIONS] (p. 277)
     * Section: [REPORT] (p. 282)
     * Section: [FILES] (p. 283)
     * Section: [JUNCTIONS] (p. 303)
     * Section: [OUTFALLS] (p. 304)
     * Section: [DIVIDERS] (p. 305)
     * Section: [CONDUITS] (p. 307)
     * Section: [ORIFICES] (p. 309)
     * Section: [OUTLETS] (p. 312)
     * Section: [XSECTIONS] (related to culverts p. 313)
     * Section: [INFLOWS] (p. 331)
     * Section: [TIMESERIES] (p. 336)
         * A [TIMESERIES] can be used in the [INFLOW] section.