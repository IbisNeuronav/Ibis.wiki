# Build Instructions
The IBIS platform is currently maintained for Ubuntu 16.04 and macOS > 10.6. The program may be compiled on various other platforms as it relies only on cross-platform libraries, but it is not guaranteed. Minimum required version of cmake is 3.5. 

These instruction assume you are compiling IBIS in a folder called `<basedir>`. We will put source code in `<basedir>/src` and build in `<basedir>/build`.
## Getting the code
`> mkdir <basedir>`  
`> cd <basedir>`   
`> git clone https://github.com/IbisNeuronav/Ibis.git src`  
  
For every official release of IBIS, a branch called `release-x.y` is created where `x.y` is the version of the release. To get the code for a particular release, do the following:  
  
`> cd src`  
`> git checkout release-x.y`  
## Installing dependencies  
### Ubuntu
A certain number of basic packages are required to build IBIS. To make sure they are installed, type the following:  
### Ubuntu 16.04
`> sudo apt-get install git cmake g++ libxt-dev qttools5-dev libqt5x11extras5-dev`  
  
### Ubuntu 14.04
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
# Contributing to Ibis
The easiest way to contribute to IBIS is by reporting a bug. Anybody can file a bug report with our [github issue tracking system](https://github.com/IbisNeuronav/Ibis/issues). Please provide as much details as possible.  
  
To contribute code to IBIS, please fork the main repository, commit your modification to a branch, squash all related commits into one meaningful commit and create a pull request. We ask that developers rebase their commit on the master current head of the master branch before submitting a pull request. This will help us keep a clean history for IBIS.