The IBIS platform is currently maintained for Ubuntu 18.04, macOS > 10.6 and Windows 10. The program may be compiled on various other platforms as it relies only on cross-platform libraries, but it is not guaranteed. Minimum required version of cmake is 3.5. 

These instruction assume you are compiling IBIS in a folder called `<basedir>`. We will put source code in `<basedir>/src` and build in `<basedir>/build`.
## Getting the code
`> mkdir <basedir>`  
`> cd <basedir>`   
`> git clone https://github.com/IbisNeuronav/Ibis.git src`  
  
For every official release of IBIS, a branch called `release-x.y` is created where `x.y` is the version of the release. To get the code for a particular release, do the following:  
  
`> cd src`  
`> git checkout release-x.y`  

## Installing dependencies 

### Ubuntu 20.04

Ibis is not yet supported. Build may be done as on Ubuntu 18.04, but using gcc-7.5. No testing has been done.

### Ubuntu 18.04

Install mandatory dependencies:

`> sudo apt-get install git cmake g++ libxt-dev qttools5-dev libqt5x11extras5-dev`

Optionally, you can also install package `cmake-qt-gui` to facilitate configuration.

OpenCL is mandatory for GPU computing, install the following extra packages: `ocl-icd-libopencl1 ocl-icd-opencl-dev opencl-headers nvidia-cuda-dev`

PointGrey has not released a driver for Ubuntu 18.04 so the cameras are not yet supported.   

Qt version released with Ubuntu 18.04 is 5.9, but IBIS supports Qt 5.12 also.

### Ubuntu 16.04

Download and install Qt 5.9 from <https://www.qt.io/download-open-source/>. Ibis doesn't build anymore with the default version of Qt distributed with Ubuntu 16.04 (Qt 5.5.1). 

Install other mandatory dependencies:

`> sudo apt-get install git cmake g++ libxt-dev qttools5-dev libqt5x11extras5-dev`

To enable plugins that require OpenCL for GPU computing, install the following extra packages: `ocl-icd-libopencl1 ocl-icd-opencl-dev opencl-headers nvidia-<driver#>-dev`

For PointGrey camera support: Install [FlyCapture2](https://www.ptgrey.com/flycapture-sdk) and the following dependencies: `libgtkmm-2.4-dev libglademm-2.4-dev libgtkglextmm-x11-1.2-dev`
  
### Ubuntu 14.04

Install mandatory dependencies:

`> sudo apt-get install git cmake libqt5-dev g++ libxt-dev`  

### macOS
The only required dependency on macOS is Qt5. The simplest way to get Qt5 is to download the latest online installer from <https://www.qt.io/download-open-source/>.   

## Building
The easiest way to build IBIS from scratch is to use the SuperBuild mechanism which will build IBIS and will also download and build all of the dependencies in the proper version and with required compilation flags. To run the SuperBuild, type this:  

`> mkdir <basedir>/build`  
`> cd <basedir>/build`  
`> cmake <basedir>/src/IbisSuperBuild`  
  
On Ubuntu, cmake should be able to find Qt5 if it is installed through the standard package manager. On macOS, where Qt is typically installed in the home folder, you might need to tell cmake where Qt5 is located:  
  
`> cmake -DQt5_DIR:PATH=<path of qt5> <basedir>/src/IbisSuperBuild`  
  
where `<path of qt5>` should be replaced by the path of the directory that contains the file `Qt5Config.cmake`.  

Once cmake succeeded just make:
  
`> make`  
