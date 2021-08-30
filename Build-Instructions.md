The IBIS platform is currently maintained for Ubuntu 20.04, macOS > 10.6 and Windows 10. The program may be compiled on various other platforms as it relies only on cross-platform libraries, but it is not guaranteed. Minimum required version of cmake is 3.5. 

These instruction assume you are compiling IBIS in a folder called `<basedir>`. We will put source code in `<basedir>/src` and build in `<basedir>/build`.
## Getting the code
`> mkdir <basedir>`  
`> cd <basedir>`   
`> git clone https://github.com/IbisNeuronav/Ibis.git src`  
  
For every official release of IBIS, a branch called `release-x.y` is created where `x.y` is the version of the release. To get the code for a particular release, do the following:  
  
`> cd src`  
`> git checkout release-x.y`  

## Installing dependencies 

### Windows 10

On Windows 10 IBIS requires the following dependencies:

CMake, OpenCL, Qt version 5.12.9, and a C++ compiler such as Microsoft Visual Studio 2019.

### Ubuntu 20.04

Install mandatory dependencies:

`> sudo apt-get install git cmake g++ libxt-dev qttools5-dev libqt5x11extras5-dev`

Optionally, you can also install package `cmake-qt-gui` to facilitate configuration.

OpenCL is mandatory for GPU computing, install the following extra packages: `ocl-icd-libopencl1 ocl-icd-opencl-dev opencl-headers nvidia-cuda-dev`

PointGrey has not released a driver for Ubuntu 18.04 so the cameras are not yet supported.   

Qt version released with Ubuntu 20.04 is 5.12.

### macOS
The only required dependency on macOS is Qt5. The simplest way to get Qt5 is to download the latest online installer from <https://www.qt.io/download-open-source/>.   

## Building

The easiest way to build IBIS from scratch is to use the SuperBuild mechanism which will build IBIS and will also download and build all of the dependencies in the proper version and with required compilation flags. To run the SuperBuild, type this:  

`> mkdir <basedir>/build`  
`> cd <basedir>/build`  
`> cmake <basedir>/src/IbisSuperBuild`  
  

### Windows 10

You may find detailed instructions in the [Build instructions on Windows 10 (Home edition)](https://github.com/IbisNeuronav/Ibis/wiki/Build-instructions-on-Windows-10-(Home-edition))

###  Ubuntu 20.04 

On Ubuntu, cmake should be able to find Qt5 if it is installed through the standard package manager. On macOS, where Qt is typically installed in the home folder, you might need to tell cmake where Qt5 is located:  
  
`> cmake -DQt5_DIR:PATH=<path of qt5> <basedir>/src/IbisSuperBuild`  
  
where `<path of qt5>` should be replaced by the path of the directory that contains the file `Qt5Config.cmake`.  

Once cmake succeeded just make:
  
`> make`  

### MacOS

You may find detailed instructions in the [Notes on building ibis on macOS Catalina version 10.15.7] (https://github.com/IbisNeuronav/Ibis/wiki/Notes-on-building-ibis-on-macOS-Catalina-version-10.15.7)