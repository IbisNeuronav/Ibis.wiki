# Git

Make sure you have Git installed
Open terminal and type: git --version

# CMake

CMake is a program that helps build software packages. It generates makefiles, which are used to build executable programs from source code.

1. Download [CMake](https://cmake.org/download/). Here is what CMake looks like when it is opened: 

![image](https://user-images.githubusercontent.com/19712227/98264843-580fa180-1f56-11eb-9737-5dd43ce456b7.png)    
Figure 1.

# Qt
Qt (pronounced “cute”) is a software to develop GUIs (like that of IBIS) and multi-platform applications.

1. Xcode must be installed before downloading Qt. 
2. Download [Qt](https://www.qt.io/download-open-source). 
3. To download Qt, you will need to make an account. Do this when prompted by the installer. 
4. Follow the Qt Setup installer
5. Download Qt 5.12.9, unless more recent versions have been successfully tested with Ibis. Selecting components: 

![image](https://user-images.githubusercontent.com/19712227/98265126-b76db180-1f56-11eb-9097-d594bb982416.png)    
Figure 2.
6. This process installs Qt in /Users/username/Qt (unless otherwise specified).

# Building Ibis

1. Make a directory to keep the source code (and builds). This directory is referred to below as basedir. In terminal, navigate to the desired folder (cd folder_name). Create a new directory (mkdir  basedir). 

2. In directory basedir, clone the Ibis repository into a directory named “src” (git clone https://github.com/IbisNeuronav/Ibis.git src)

3. Make a directory for the build (mkdir build).

4. So far, the Ibis source code is downloaded in src and a directory for the build is created. The basedir directory (called “ibis” here) should look like this: 

![image](https://user-images.githubusercontent.com/19712227/98265529-2f3bdc00-1f57-11eb-8dbf-7ce40bc09d92.png)    
Figure 3.

5. Now, it’s time to build Ibis! For the first time building Ibis, it is easiest to use the SuperBuild mechanism (see basedir/src/IbisSuperBuild). The SuperBuild mechanism builds the dependencies Ibis requires, for example VTK and ITK. In future builds, these dependencies can be accessed so another SuperBuild is not required. 
6. To build Ibis, CMake is used to create a makefile from the source code. The makefile contains instructions to build programs. Open CMake. In the “source code” field, enter the path to IbisSuperBuild (basedir/src/IbisSuperBuild). In the “build binaries” field, enter the path to build (basedir/build). Next, press Configure (red box in the figure below). 

![image](https://user-images.githubusercontent.com/19712227/98265764-7aee8580-1f57-11eb-9c3a-06863867562d.png)    
Figure 4.

7. There will most likely be an error. This happens because CMake cannot find Qt. No problem! Replace Qt5_DIR-NOTFOUND (the blue box in the figure below) with the path to Qt5. This should be /Users/username/Qt/5.12.9/clang_64/lib/cmake/Qt5, unless the path to Qt is different.

![image](https://user-images.githubusercontent.com/19712227/98266067-dae52c00-1f57-11eb-873e-51bd5f736e5e.png)    
Figure 5.

8. Press Configure again. Now, CMake should look something like the figure below. You have the option to build Elastix and OpenCV. These may be required to use some Ibis plug-ins, but are not required for basic functionality. Check the boxes if you want them built. Press Configure again.

![image](https://user-images.githubusercontent.com/19712227/98266270-18e25000-1f58-11eb-8e45-d17e313e21de.png)    
Figure 6.




