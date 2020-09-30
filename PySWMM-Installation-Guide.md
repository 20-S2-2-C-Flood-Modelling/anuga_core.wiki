## 1. Compile SWMM for your computer

First, you need a version of SWMM that can couple with an overland model and be called externally.

    git clone --branch feature-2dflood --depth 1 https://github.com/20-S2-2-C-Flood-Modelling/Stormwater-Management-Model
    cd Stormwater-Management-Model
    mkdir build
    cd build
    cmake ..
    cmake --build .
    cd lib
You should see a dynamic library named `libswmm` (ending in `.dll` for Windows, `dylib` for Mac, `.so` for Linux) in `Stormwater-Management-Model/build/lib`. Rename it to `swmm.[dll/dylib/so]` and move it into PySWMM.


## 2. Install PySWMM

First, clone the PySWMM source code.

    git clone --depth 1 https://github.com/20-S2-2-C-Flood-Modelling/pyswmm

Then move the dynamic library into `pyswmm/pyswmm/lib/[windows/macos/linux]`, as appropriate for your OS.

Install PySWMM with:

    cd pyswmm
    python setup.py install --record installed_files.txt

You can remove PySWMM with:

    xargs rm -rf < installed_files.txt