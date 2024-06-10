IBIS communicates with hardware devices such as tracking systems, ultrasound machines and video camera through IbisHardwareIGSIO.

# IbisHardwareIGSIO
In order to support a large range of hardware devices, we make use of the OpenIGTLinkIO library that can receive data from any OpenIGTLink-compatible device, most commonly the [Plus Toolkit](https://plustoolkit.github.io/). The PlusServer (part of the PLUS Toolkit) is an external executable that supports communication with a wide variety of hardware devices and transmits data to clients using a generic protocol: [OpenIGTLink](http://openigtlink.org/developers/spec). Using this protocol, IBIS is able to connect to any device supported by PLUS and recover the streamed data. 

## Building Plus support
The SuperBuild process of IBIS can automatically build support for PlusToolkit (and any other OpenIGTLink-enabled device) by checking the option IBIS_BUILD_DEFAULT_HARDWARE_MODULE in CMake. If building Ibis independently (without the SuperBuild, one needs to separately compile OpenIGTLink and OpenIGTLinkIO and set the search paths accordingly when configuring IBIS with CMake. 

## Using Plus with IBIS
IBIS can simultaneously connect to multiple plus servers. The servers can be running on the same machine, in which case they can be started and connected to automatically when IBIS starts or they can be running on a different machine and optionally connected to automatically when IBIS starts.

IBIS relies on a series of configuration files located in `<Home Directory>/.ibis/PlusToolkit` to interact with PlusToolkit: 
* **IbisPlusConfigFiles (dir)**: contains a specification of tools to instantiate in IBIS, a list of PlusServers to start and/or connect to and associations between devices exported by Plus servers and IBIS tools attributes (images/video and transforms). (See more details in [Writing Configuration Files for Plus Server](https://github.com/IbisNeuronav/Ibis/wiki/Writing-Configuration-Files-for-Plus-Server).)
* **PlusConfigFiles (dir)**: PlusServer config files that can be used to start local PlusServers.
* **ToolModels (dir)**: CAD models that may be used by xml files in IbisPlusConfigFiles.
* **Images (dir)**: Images that may be used by xml files in PlusConfigFiles,

## A basic example
Examples of configuration files may be found at [Hardware Configuration Examples](https://github.com/IbisNeuronav/IbisExampleData/tree/master/HardwareConfigurationExamples).
You may find out how to write configuration files in [Writing Configuration Files for Plus Server](https://github.com/IbisNeuronav/Ibis/wiki/Writing-Configuration-Files-for-Plus-Server)