Ibis communicates with hardware devices such as tracking systems, ultrasound machines and video camera with two different modules:

* IbisHardwareModuleIGSIO (preferred)
* IbisHardwareModule (legacy)

# IbisHardwareModuleIGSIO
In order to support a large range of hardware devices, we have developed a new module (IbisHardwareModuleIGSIO) that can receive data from any OpenIGTLink-compatible device, most commonly the [Plus Toolkit](https://plustoolkit.github.io/). The Plus Toolkit is an external executable that supports communication with a wide variety of hardware devices and transmits the data to clients using a generic protocol: [OpenIGTLink](http://openigtlink.org/developers/spec). Using this protocol, Ibis is able to connect to the PlusToolkit program and recover the data. 

## Building Plus support
The SuperBuild process of Ibis can automatically build support for PlusToolkit (and any other OpenIGTLink-enabled device) by checking the option IBIS_BUILD_IGTL_HARDWARE_SUPPORT in CMake. If building Ibis independently (without the SuperBuild, one needs to separately compile OpenIGTLink and OpenIGTLinkIO and checking option IBIS_BUILD_IGSIO_HARDWARE_MODULE in CMake. 

## Using Plus with Ibis
Ibis can simultaneously connect to multiple plus servers. The servers can be running on the same machine, in which case they can be started and connected to automatically when Ibis starts or they can be running on a different machine and optionally connected to automatically when Ibis starts.

For the moment, Ibis relies on a series of configuration files located in `<Home Directory>/.ibis/PlusToolkit` to interact with PlusToolkit: 
* **IbisPlusConfigFiles (dir)**: contains a specification of tools to instantiate in Ibis, a list of PlusServers to start and/or connect to and associations between devices exported by Plus servers and Ibis tools attributes (mainly images/video and transforms for now)
* **PlusConfigFiles (dir)**: PlusServer config files that can be used to start local PlusServers Ibis in connecting to.
* **ToolModels (dir)**: CAD models that may be used by xml files in IbisPlusConfigFiles 
* **Images (dir)**: Images that may be used by xml files in PlusConfigFiles 

## A basic example
Examples of configuration files may be found at [Hardware Configuration Examples](https://github.com/IbisNeuronav/IbisExampleData/tree/master/HardwareConfigurationExamples).
You may find out how to write configuration files in [Writing Configuration Files for Plus Server](https://github.com/IbisNeuronav/Ibis/wiki/Writing-Configuration-Files-for-Plus-Server)

# IbisHardwareModule (legacy)

The legacy module is limited to the following devices:

* Tracking: NDI Polaris systems
* US images: Video4Linux2 (V4L2) compatible capture card
* Live video for augmented reality (AR): FlyCapture SDK (for PointGrey cameras) or V4L2
* The module can build only on the currently supported version of Linux.

## Building
Build is controlled by option IBIS_BUILD_HARDWARE_MODULE in CMake. The option is only available on Linux and is not shown on Windows or Mac. Support for PointGrey cameras is not turned on by default since it requires installing the FlyCapture2 SDK from PointGrey. PointGrey support is enabled with option USE_POINT_GREY_CAMERA in CMake.