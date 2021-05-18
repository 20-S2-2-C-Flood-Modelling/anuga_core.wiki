# Installation Guide
The total installation contains four parts:
 * Anuga
     * ANUGA installation
     * Config conda environment
 * SWMM
     * Clone original PySWMM project
     * Development version of PySWMM installation

## ANUGA installation
### Miniconda
Download and run the Miniconda installer. Choose the 64 bit python 3.8 version.

Install miniconda: https://docs.conda.io/en/latest/miniconda.html

On Ubuntu, run a command like
```
sh Miniconda3-latest-Linux-x86_64.sh
```
If it asks for whether you wish the installer to initialize Miniconda3 by running conda init? Say Yes

To ensure the path is set correctly, you should run the activate script. It lives in the miniconda3/bin directory. The miniconda3 directory should be located in your home directory.

You will have to run the activate script every time you open up a terminal to run anuga. Highly recommand adding the command source ~/miniconda3/bin/activate to your .bashrc file.
### Install the c compilers
You need to compile the c extensions in ANUGA. In Ubuntu you would install compiler as follows
```
sudo apt install gcc g++
```
If you meet some problems in installing gcc g++, then try
```
sudo apt-get update
```
### Clone ANUGA via git
Our preferred method of installing anuga and updating is to use git (Though you can use subverson or download a zipped file).

To obtain the anuga repo from github use git clone i.e.
```
git clone git@github.com:20-S2-2-C-Flood-Modelling/anuga_core.git
```
Or, if you don't have the key, try:
```
git clone https://github.com/20-S2-2-C-Flood-Modelling/anuga_core.git
```
## Config conda environment
```
conda create -n anuga_env --yes python=3.7 gdal pip nose numpy scipy netcdf4 matplotlib dill cython future gitpython

source activate anuga_env

pip install triangle
pip install Pmw
pip install pymetis
pip install mpi4py

python setup.py build
python setup.py install
```
## Clone original PySWMM project
```
git clone https://github.com/OpenWaterAnalytics/pyswmm.git
```
Rename the folder to pyswmm_old
```
mv pyswmm pyswmm_old
```
## Development version of PySWMM installation
### Install development version of PySWMM
```
git clone --depth 1 https://github.com/20-S2-2-C-Flood-Modelling/pyswmm
```
### Compile SWMM for your computer
First, you need a version of SWMM that can couple with an overland model and be called externally.
```
git clone --branch feature-2dflood --depth 1 https://github.com/20-S2-2-C-Flood-Modelling/Stormwater-Management-Model
cd Stormwater-Management-Model
mkdir build
cd build
cmake ..
cmake --build .
cd lib
```
You should see a dynamic library named libswmm5 (ending in .dll for Windows, dylib for Mac, .so for Linux) in Stormwater-Management-Model/build/lib. Rename it to swmm.[dll/dylib/so] and move it into PySWMM.
Install PySWMM with:
```
cd pyswmm
python setup.py install --record installed_files.txt
```
