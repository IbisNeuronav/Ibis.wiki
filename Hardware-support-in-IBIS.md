IBIS communicates with hardware devices such as tracking systems, ultrasound machines and video camera through IbisHardwareIGSIO.

# IbisHardwareIGSIO
In order to support a large range of hardware devices, IBIS makes use of the [OpenIGTLinkIO](https://igsio.github.io/) library that can receive data from any OpenIGTLink-compatible device, most commonly the [Plus Toolkit](https://plustoolkit.github.io/). The PlusServer (part of the PLUS Toolkit) is an external executable that supports communication with a wide variety of hardware devices and transmits data to clients using a generic protocol: [OpenIGTLink](http://openigtlink.org/developers/spec). Using this protocol, IBIS is able to connect to any device supported by PLUS and recover the streamed data. 

## Building Hardware support
The SuperBuild process of IBIS can automatically build support for OpenIGTLink-enabled devices by checking the option IBIS_BUILD_DEFAULT_HARDWARE_MODULE in CMake. If building Ibis independently (without the SuperBuild, one needs to separately compile OpenIGTLink and OpenIGTLinkIO and set the search paths accordingly when configuring IBIS with CMake. 

## Using Plus with IBIS
IBIS can simultaneously connect to multiple PLUS Servers. The servers can be running on the same machine, in which case they can be started and connected to automatically when IBIS starts or they can be running on a different machine and optionally connected to automatically when IBIS starts.

IBIS relies on a series of configuration files located in `<Home Directory>/.ibis/PlusToolkit` to interact with PlusToolkit ( **IbisPlusConfigFiles** consists of files read by IBIS and **PlusConfigFiles** files read by PlusServer). All configuration files are in XML format.: 
* **IbisPlusConfigFiles (dir)**: contains a specification of tools to instantiate in IBIS, a list of PlusServers to start and/or connect to and associations between devices exported by Plus servers and IBIS tools attributes (images/video and transforms). (See more details [below](https://github.com/IbisNeuronav/Ibis/wiki/Hardware-support-in-IBIS#ibis-configuration-files).)
* **PlusConfigFiles (dir)**: PlusServer config files that can be used to start local PlusServers. (See more details [below](https://github.com/IbisNeuronav/Ibis/wiki/Hardware-support-in-IBIS#plus-server-configuration-files).
* **ToolModels (dir)**: CAD models that may be used by xml files in IbisPlusConfigFiles.
* **Images (dir)**: Images that may be used by xml files in PlusConfigFiles,

## A basic example
Examples of configuration files may be found at [Hardware Configuration Examples](https://github.com/IbisNeuronav/IbisExampleData/tree/master/HardwareConfigurationExamples).
You may find out how to write configuration files in [Writing Configuration Files for Plus Server](https://github.com/IbisNeuronav/Ibis/wiki/Writing-Configuration-Files-for-Plus-Server)

# IBIS Configuration Files 
IBIS configuration files are stored in $HOME/.ibis/PlusToolkit/IbisPlusConfigFiles. A configuration should contain 3 sections: `Servers`, `Tools` and `Associations`. Each of these should have an `NumberOfElements` tag to specify the number of elements that the section contains. `Servers` describe hosts that will stream data. In the example below, PlusServer runs on the same machine as the IBIS software. `Tools` describe objects in Ibis that will be associated with data being streamed. In the example below, Webcam is the only tool used, a CameraObject. `Associations` describe the pairing between hosts and objects. In the example below, the camera will receive its image data from the connected PlusServer.

```xml
<!DOCTYPE configML>
<configuration>
    <Servers>
        <NumberOfElements value="1"/>
        <Element_0>
            <ServerName value="Local" />
            <IPAddress value="localhost" />
            <Port value="18944" />
            <StartAuto value="0" />
            <ConnectAuto value="1" />
            <PlusConfigFile value="opencv-camera-no-tracking-plus.xml" />
        </Element_0>
    </Servers>
    <Tools>
        <NumberOfElements value="1"/>
        <Element_0>
            <ToolName value="Webcam"/>
            <ToolType value="Camera"/>
            <ToolParamFile value="ToolParams/Logitech_webcam.xml"/>
            <ToolModelFile value="Camera.ply"/>
        </Element_0>
    </Tools>
    <Associations>
        <NumberOfElements value="1"/>
        <Element_0>
            <DeviceName value="Image_Reference"/>
            <ToolName value="Webcam"/>
            <ToolPart value="Image"/>
        </Element_0>
    </Associations>

</configuration>
```

Every server is described in `Element_n` section:
* `ServerName`
* `IPAddress`
* `Port`
* `StartAuto` is a boolean specifying automatic start of the server ( 0 or 1 ). When on, IBIS will try to launch a PlusServer with the specified configuration (dependent on the PlusServer path being present in the IBIS settings).
* `ConnectAuto` is a boolean specifying automatic connection to the server ( 0 or 1 ). When on, IBIS will try to connect to the server upon successful loading of the configuration.
* `PlusConfigFile` is the name of the PlusServer config file that will be used if `StartAuto` is set to true. That file must be placed in $HOME/.ibis/PlusToolkit/PlusConfigFiles.

Every tool is described in the `Element_n` section:
* `ToolName` is the name of the tool and needs to match the `ToolName` of the corresponding Associations.
* `ToolType` is the type of tool and can be one of `Camera`, `UsProbe` or `Pointer`.
* `ToolParamFile` is a file containing the tool parameters (e.g. the calibration matrix). It will be generated and saved in the ToolParams folder by IBIS if absent.
* `ToolModelFile` is a file containing the geometry of the model representing the tool.

Every association is described in `Element_n` section:
* `DeviceName` (needs to match the `Transform Name` or `Image Name` in the Plus configuration)
* `ToolName` (needs to match the `ToolName` given in the `Tools` section)
* `ToolPart` is the type of message and can be one of `Image`, `ImageAndTransform`, `Transform` or `Video`.

# Plus Server Configuration Files

You may find out how to write Plus config files at [Plus applications user manual](http://perk-software.cs.queensu.ca/plus/doc/nightly/user/Configuration.html).