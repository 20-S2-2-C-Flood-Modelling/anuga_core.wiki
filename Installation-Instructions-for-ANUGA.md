[toc] 

# Introduction

This page describes how to use `miniconda` to install `anuga` on Ubuntu. It allows you to only install the packages that are needed (so is a bit quicker).

We use `python` as our programming environment together with a number of standard python packages such as `numpy, scipy, matplotlib, netcdf4, gdal`.
But our preferred option is now Miniconda.

We are actively coupling ANUGA and SWMM (PySWMM) so that anyone could use to simulate flood scenarios or validate existing models.

Note that, ANUGA uses `python 3.8` version.



# Installation instruction for ANUGA on Ubuntu

## Miniconda

Download and run the [Miniconda](http://conda.pydata.org/miniconda.html) installer. Choose the 64 bit `python 3.8` version.

- Install miniconda: https://docs.conda.io/en/latest/miniconda.html

- Or, on Ubuntu this would be a command like

  ```
      sh Miniconda3-latest-Linux-x86_64.sh
  ```

  If it asks for whether you wish the installer to initialize Miniconda3 by running conda init? Say Yes

To ensure the path is set correctly, you should run the `activate` script. It lives in the `miniconda3/bin` directory. The `miniconda3` directory should be located in your home directory.

You will have to run the `activate` script every time you open up a terminal to run `anuga`. I suggest adding the command `source ~/miniconda3/bin/activate` to your `.bashrc` file.

## Install the c compilers

You need to compile the c extensions in ANUGA. In Ubuntu you would install compiler as follows

```
sudo apt install gcc g++
```

## Clone ANUGA via git

Our preferred method of installing `anuga` and updating is to use `git` (Though you can use subverson or download a zipped file).

To obtain the anuga repo from github use `git clone` i.e.

```
git clone git@github.com:20-S2-2-C-Flood-Modelling/anuga_core.git
```

Or, if you don't have the key, try:

```
git clone https://github.com/20-S2-2-C-Flood-Modelling/anuga_core.git
```

## ANUGA python package dependencies

Assuming `conda` is now installed and activated, we can create a separate environment for `anuga` with the required packages, via the `conda create` command.

Now install all the packages via

```
conda create -n anuga38 -c conda-forge python=3.8.2 git pip nose numpy scipy netcdf4 matplotlib gdal dill cython future openmp mpi4py gitpython
```

You should now have an anuga_core directory.

Now go to the directory anuga_core

```
cd anuga_core
```

and then activate this new environment

```
conda activate anuga38
```

## Install ANUGA

Now build and install anuga in the directory anuga_core. 

### Installing as a developer

From the terminal, run

```
python setup.py develop
```

and set PYTHONPATH to your working directory (should end with /anuga_core). This is typically done in .bashrc as export PYTHONPATH=<anuga core directory>

### Installing as a user

From the terminal, run

```
python setup.py install
```

## Run Unit tests

From the anuga_core directory run the unit tests via

```
python runtests.py
```

And also run the validation tests (this takes a long time) via

```
python run_validations.py
```

We also have a shell script called runtests38.sh that will run the last few commands up into one command.



# Installation instruction for ANUGA on Windows 10 using 'Ubuntu on Windows'

Starting from Windows 10, it is possible to run an Ubuntu Bash console from Windows. This can greatly simplify the install for Windows users. You'll still need administrator access though.

After installing Windows Subsystem, you need to just follow the standard Ubuntu install instructions in the ***Installation instruction for ANUGA on Ubuntu*** part.

## Install Windows Subsystem

See more details in the *Guide of how to enable “Ubuntu on Windows”* : https://docs.microsoft.com/en-au/windows/wsl/install-win10 

Note that, ANUGA uses `Ubuntu 20.04 LTS`.

### Enable "Windows Subsystem for Linux"

Open PowerShell as Administrator and run:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

and then restart your computer.

### Install the Linux distribution

Install the [Ubuntu 20.04 LTS](https://www.microsoft.com/store/apps/9n6svws3rx71).

Currently at installation stage there's no special requirement of interfaces, a console will be enough for all functionalities. You could alternatively choose to install WSL 1 or WSL 2 before this step and set as your default version, more details could be seen from the *Guide of how to enable “Ubuntu on Windows”* : https://docs.microsoft.com/en-au/windows/wsl/install-win10.

### Set up a new distribution

You will be asked to create a new account and password, remember it will not be displayed while entering it, also it will be used all the time during installation while using `sudo` command, just choose one easy to remember.

## Install ANUGA

Use `apt-get` to install `git` via:

```
sudo apt-get install git
```

Then, just follow the ***Installation instruction for ANUGA on Ubuntu*** to install ANUGA.



# Installation instruction for PySWMM on Ubuntu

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

### Go to the Directory

First, you should go to the directory pyswmm.

The path **might** default to:

```
$ cd miniconda3/lib/python3.8/site-packages/pyswmm
```

But it depends on your computer's path settings.

### Run Quick Examples of Simulation Module

Then, you can run some quick examples that steps through a simulation using `python` :

There are many samples in `tests/data/` in folder `pyswmm`, and you can try any one of them.

Take `model_rain.inp` for examples:

Initialize using with statement. This automatically cleans up after a simulation

```
>>> from pyswmm import Simulation
>>>
>>> with Simulation('tests/data/model_rain.inp') as sim:
...     for ind in sim:
...         pass
```

Initialize the simulation and execute. This style does not allow the user to interact with the simulation. However, this approach tends to be the fastest.

```
>>> from pyswmm import Simulation
>>>
>>> sim = Simulation('tests/data/model_rain.inp')
>>> sim.execute()
```

Initialize a simulation and iterate through a simulation. This approach requires some clean up.

```
>>> from pyswmm import Simulation
>>>
>>> sim = Simulation('tests/data/model_rain.inp')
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
>>> with Simulation('tests/data/model_rain.inp') as sim:
...     sim.step_advance(300)
...     for step in sim:
...             print(sim.current_time)
```

See more details about the calling methods of more module interfaces:  https://pyswmm.readthedocs.io/en/latest/reference/

# Installation instruction for SWMM on Windows

< TODO >

# Conclusion

Hopefully all the unit tests pass. As this is bleeding edge there are sometimes a small number of failures as this is a work in progress.

## More Information

Have a look at the examples in the directory `anuga_core/examples` and `anuga_core/doc` to see how to use anuga.

Move and update the official installation instructions: https://github.com/GeoscienceAustralia/anuga_core/wiki/Install-ANUGA-on-Ubuntu-(using-Miniconda). These instructions may have to be updated. 

Have a look at the ANUGA manual: https://www.researchgate.net/publication/318511561_ANUGA_User_Manual_Release_20

Try following the learning examples at the ANUGA clinic: https://colab.research.google.com/github/stoiver/anuga-clinic-2018/blob/master/notebooks/notebook1.ipynb

## Updating for ANUGA

From time to time you should update your version of anuga.

Fire up a command line and run `source ~/miniconda2/bin/activate`, change into the `anuga_core` directory and run

```
git pull
```

Then re-install the latest version of the code and check the unit tests via:

```
   python setup.py install
   python runtests.py
   python run_validations.py
```
