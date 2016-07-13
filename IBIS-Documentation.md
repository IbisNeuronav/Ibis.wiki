# Build Instructions
The IBIS platform is currently maintained for Ubuntu 14.04 and macOS > 10.6. The program may be compiled on various other platforms as it relies only on cross-platform libraries, but it is not guaranteed. 

These instruction assume you are compiling IBIS in a folder called `<basedir>`. We will put source code in `<basedir>/src` and build in `<basedir>/build`.
## Getting the code
`>mkdir <basedir>;cd <basedir>`  
`>git clone https://github.com/IbisNeuronav/Ibis.git src`  
## Installing requirements
### Ubuntu 14.04
To install the required packages:  
`> sudo apt-get install git cmake libqt5-dev g++ libxt-dev`  
### macOS
The only required dependency on macOS is Qt5. The simplest way to get Qt5 is to download the latest online installer from <https://www.qt.io/download-open-source/>.
# Contributing to Ibis