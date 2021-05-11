# Tasks and Contributions

This log only contains the tasks of research and documentation (Which cannot be found in the git history). The coding log can be checked in git histories in different branches. 

|No. |Update date |Duration| Members    | Overviews of Task    | Link to Details |
|:--------------:|:-----------:|:------:|:---------------|:--|:----:|
|1|2021-03-11| one week |ANUGA developers and SWMM developers| Learn the new libs in ANUGA|[New lib learning outcome](https://docs.google.com/document/d/1PuvEQM0brV_urakY4JpIxTewAmc0Fhtt80VIUou2jdY/edit?usp=sharing)|
|2|2021-03-11| one week |ANUGA developers and Chen| Learn clients example constructed with new libs|[test_volume_inlet_op.py](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/master/pan_examples/test_volume_inlet_op.py) & [test_volume_inlet_op2.py](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/master/pan_examples/test_volume_inlet_op2.py)|
|3|2021-03-11| one week|Zijun Zhang|Check the reason of water loss on pySWMM end|[Brief conclusion of Continues Error](https://drive.google.com/file/d/18Lf4fQXxKiCykfG0PI42neCPOF0n5fBe/view?usp=sharing) & [Continue errors introduced in SWMM Manual](https://drive.google.com/file/d/1Py4DXjGSilKp6dskxra3VeoWGZOJVeUU/view?usp=sharing)|
|4|2021-03-11| one week|Chen Huang|Construct the input file of pipe system for Y-shape case, and study the limitation when constructing the pipe system.|[2inlets_simple.inp](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/Pan/pan_examples/2inlets_simple.inp) & [3inlets_simple.inp](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/Pan/pan_examples/3inlets_simple.inp) & [Y-shape pipe research on SWMM](https://drive.google.com/file/d/1NCCrcLpN0C9LQ0x_3j9Ud1p59zJRXTVm/view?usp=sharing)|
|5|2021-03-11| two weeks|Zheyuan Zhang & Lixin Hou|Inspect the reason why the sequence of simulation steps affects the water loss; whether it is attributed to the coupling method |-|
|6|2021-03-18| one week| Pan| Implement the basic coupling and check with the "pipe test.inp" to validate the model|-|
|7|2021-03-18| one week| Zijun Zhang| Construct the Gantt chart to briefly demonstrate the goals of the semester and each sprint|cancelled|
|8|2021-03-18| one week| Chen Huang| Construct a separate file to briefly log the reflection of each sprint and visualizing on the landing page|[Regular Reflection](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/wiki/Regular-Reflection)| 
|9|2021-03-21| -| Chen Huang|Debug the pipe system ".inp" files as water cannot be coupled|Change the simulation mode from "Kinematic" to "Dynwave"|
|10|2021-03-21| -|Chen Huang|Try to contact with the author of feature-2d-flood to ask suggestions about the potential water loss in coupling openings|Email[haven't got response]|
|11|2021-03-21|-| Yijie|Update the install & updating instruction of ANUGA due to the new libs| [Installation Guide Version 2021.3.21](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/wiki/Installation-Guide-Version-2021.3.21)
|12|2021-03-21| one week|Pan, Lixin, Yijie, Ming|Debugging the Y-shape case and finish the coding tasks|[Y-shape case](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/Pan/pan_examples/test_Yshape.py) & [report](https://drive.google.com/file/d/1Qnej9HBsD64QtUwRuXbJNfPAsFuvWQki/view?usp=sharing)|
|13|2021-03-25| one week|Zijun Zhang|Using mind chart to replace the Gantt chart to show the deliverables on landing page|[Mind chart on landing page](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/wiki)|
|14|2021-03-25| one week|Zijun Zhang, Mingda Zhent & Chen Huang|Investigate swmm errors with different settings|[Error analysis for Y-shape case](https://drive.google.com/file/d/1JgG9ztObW9Kc1OC-wFFVc1N4wR0RKkwL/view?usp=sharing) & [Error analysis for simple pipe](https://drive.google.com/file/d/1gKHEuaLR6SRx2FGBmZNm8VZCEvbp0DB_/view?usp=sharing)|
|15|2021-03-25| one week|ANUGA developers|Validate the loss function on ANUGA end|[inlet.volume vs culvert.volume(report)](https://drive.google.com/file/d/1RJU8MbrzCh5TbC1pNSjNdeVzpQqjfJAY/view?usp=sharing)|
|16|2021-03-25| one week|Zheyuan Zhang|Update the install and update instruction of pySWMM|[Instruction of pySWMM](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/wiki/Installation-Instructions-for-the-original-versions-of-SWMM-&-PySWMM)|
|17|2021-04-03| -|Chen Huang|Adding the comments on the response from SWMM authors and some questions required to ask for the authors|[Comments and questions on the response from SWMM author](https://drive.google.com/file/d/1VLaopI85jcKK0_pz6CkksZL__tJodTWD/view?usp=sharing)|
|18|2021-04-05| -|Lixin Hou|summarize the difference between two different ".inp" files and found increase the maximum depth of node[J1] would decrease the water loss|[difference between parameters in .inp files](https://docs.google.com/spreadsheets/d/11KBW61vBMgJQNCjFMyGLuM4Tt0s-yZZgpWampBDCSR4/edit?usp=sharing)|
|19|2021-04-07| -|Zijun Zhang, Chen| Consultation: The parameters in PySWMM and how to calculate the water volume in pipe system|[Open Question about PySWMM](https://github.com/OpenWaterAnalytics/Stormwater-Management-Model/issues/111?_pjax=%23js-repo-pjax-container)|
|20|2021-04-21| -|Zijun Zhang|Report: A guess and attempt about solving water loss|[A guess and attempt about solving water loss](https://drive.google.com/file/d/1GG8-UuhiVQ9adcpWAKDEK7Bfb9QJqLF0/view?usp=sharing)|
|21|2021-04-27| -|Pan|Isolated pyswmm report|[report](https://app.neptune.ai/panxnan/test/experiments?split=tbl&dash=charts&viewId=standard-view)|
|22|2021-04-27| one week|Zheyuan, Lixin, Chen| coupling method review| ALL good, the corresponding file: [itzi code](https://github.com/ItziModel/itzi/blob/dev/itzi/drainage.py), [feature-2dflood](https://github.com/20-S2-2-C-Flood-Modelling/Stormwater-Management-Model/blob/feature-2dflood/src/coupling.c) and [pyswmm sim.](https://github.com/20-S2-2-C-Flood-Modelling/pyswmm/blob/master/pyswmm/swmm5.py)|
|23|2021-04-27| one week| Chen, Lixin| water loss revise by flooding|[water loss study](https://drive.google.com/file/d/16IWwR9PaQTvG2UuwWQy0hXg-7AMKM2jH/view?usp=sharing)|
|24|2021-04-27| two weeks| Zijun, Ming, Lixin| showcase video|[Showcase video](https://drive.google.com/file/d/10Ah6tJqJiqcLe_YSf-aIpR7QacMrDHu9/view?usp=sharing)|
|25|2021-05-03| one week| Pan| Flooding research|[report link](https://www.evernote.com/l/AopUQSfvhPRCHKYkINA-R7n8-EXHbHDmCUY)|

|26|2021-05-06| one week| Zheyuan| Research documents added for swmm coupling and stride|[swmm stride link](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/Zheyuan/zzyyshape_validate/swmm_coupling_stride.py), [swmm coupling link](https://github.com/20-S2-2-C-Flood-Modelling/anuga_core/blob/Zheyuan/zzyyshape_validate/swmm_coupling_flow.md)|



