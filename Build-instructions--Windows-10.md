


# Getting the code

You can use the program "git bash", which offers a command line to execute instructions.

First, create a directory to store the code.    
\> mkdir \<basedir\>

Next, download the code of Ibis in \<basedir\>.    
\> cd \<basedir\>    
\> git clone https://github.com/IbisNeuronav/Ibis.git    

Make sure that the path <basedir> path is not too long or you will get an error of the type "...source code directory path length is too long (56 > 50)" later when trying to compile the Ibis executable file.

# Installing dependencies

On Windows 10 Home edition, Ibis requires the following dependencies:

CMake, OpenCL, Qt version 5.12.9, and a C++ compiler such as Microsoft Visual Studio 2019. 

A manual on how to install OpenCL on Windows can be found here:    
 https://streamhpc.com/blog/2015-03-16/how-to-install-opencl-on-windows/     
Additionally, make sure to restart the computer so that OpenCL is recognized by the system.

# Building

The easiest way to build IBIS from scratch is to use the SuperBuild mechanism, which will build IBIS and will also download and build all of the dependencies (except CMake, OpenCL, Qt, and the C++ compiler) in the proper version and with required compilation flags. To run the SuperBuild, type this:

\> mkdir \<basedir\>/build    
\> cd \<basedir\>/build    
\> cmake \<basedir\>/Ibis/IbisSuperBuild    

Some variables that may have to be set using CMake are:

Qt5_DIR (Example of a possible path C:\Qt\Qt5.12.9\5.12.9\msvc2017_64\lib\cmake\Qt5)

When compiling OpenCV, CMAKE_BUILD_TYPE also needs to be filled to the desired build type.

Finally, once the SuperBuild is done, Ibis itself needs to be compiled separately, because it can only be compiled with one type at a time. Some examples of types are "Debug", "Release", etc. 

In order to do it:    

\> cd \<basedir\>/build/Ibis    
\> cmake \<basedir\>/Ibis

Set the variable CMAKE_CONFIGURATION_TYPES to the desired type. For example,  "Debug".

Once compiled, the Ibis executable file can be found in the directory    
\<basedir\>/build/Ibis/Ibis/Debug/ibis.exe.


