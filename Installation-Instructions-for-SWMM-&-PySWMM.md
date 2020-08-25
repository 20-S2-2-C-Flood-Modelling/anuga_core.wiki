
# Table of Contents

1. [Installation Instructions for SWMM](#Installation Instructions for SWMM)
2. [Installation Instructions for PySWMM on Ubuntu](#Installation Instructions for PySWMM on Ubuntu)

# Installation Instructions for SWMM

Get the latest version of SWMM from <https://www.epa.gov/water-research/storm-water-management-model-swmm>

# Installation Instructions for PySWMM on Ubuntu

## Install PySWMM

Get the latest version of PySWMM from https://pypi.python.org/pypi/pyswmm/

```
$ pip install pyswmm
```

To get the git version do

```
$ git clone https://github.com/OpenWaterAnalytics/pyswmm.git
```

## Run sample of PySWMM for Testing


### Run Quick Examples of Simulation Module

Then, you can run some quick examples that steps through a simulation using `python` :

There are many samples in `tests/data/` in folder `pyswmm`, and you can try any one of them.

**Note that** : The path in the code below just **might** default to `miniconda3/lib/python3.8/site-packages/pyswmm/tests/data/model_rain.inp`

But it depends on your computer's path settings.

Take `model_rain.inp` for examples:

Initialize using with statement. This automatically cleans up after a simulation

```
>>> from pyswmm import Simulation
>>>
>>> with Simulation('miniconda3/lib/python3.8/site-packages/pyswmm/tests/data/model_rain.inp') as sim:
...     for ind in sim:
...         pass
```

Initialize the simulation and execute. This style does not allow the user to interact with the simulation. However, this approach tends to be the fastest.

```
>>> from pyswmm import Simulation
>>>
>>> sim = Simulation('miniconda3/lib/python3.8/site-packages/pyswmm/tests/data/model_rain.inp')
>>> sim.execute()
```

Initialize a simulation and iterate through a simulation. This approach requires some clean up.

```
>>> from pyswmm import Simulation
>>>
>>> sim = Simulation('miniconda3/lib/python3.8/site-packages/pyswmm/tests/data/model_rain.inp')
>>> for ind in sim:
...     pass
>>>
>>> sim.close()
```

### More Interactive Method for Testing

Compared with the quick examples above, this method can interact with the model in the simulation process, such as customizing a parameter at a certain time point, and obtaining the simulation results at any time, etc., with better interaction.

Also take `model_rain.inp` for examples:

```
>>> from pyswmm import Simulation
>>> with Simulation('miniconda3/lib/python3.8/site-packages/pyswmm/tests/data/model_rain.inp') as sim:
...     sim.step_advance(300)
...     for step in sim:
...             print(sim.current_time)
```

See more details about the calling methods of more module interfaces:  https://pyswmm.readthedocs.io/en/latest/reference/

