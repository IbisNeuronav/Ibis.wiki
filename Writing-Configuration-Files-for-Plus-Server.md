We use two sets of configuration files. One set **IbisPlusConfigFiles** consists of files read by IBIS, the other one **PlusConfigFiles** of files read by Plus Server. All configuration files are in XML format.

# IBIS Configuration Files 
IBIS configuration files are stored in $HOME/.ibis/PlusToolkit/IbisPlusConfigFiles. They contain 3 sections: Servers, Tools and Association. Below is an example of such configuration file:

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

A configuration should contain 3 sections: Servers, Tools and Associations. Each of these should have an NumberOfElements tag to specify the number of elements that the section contains. Servers describe hosts that will stream data. In the example above, PlusServer runs on the same machine as the IBIS software. Tools describe objects in Ibis that will be associated with data being streamed. In the example above, Webcam is the only tool used, a CameraObject. Associations describe the pairing between hosts and objects. In the example above, the camera will receive its image data from the connected PlusServer.

Every server is described in Element_n section:
* ServerName
* IPAddress
* Port
* StartAuto is a boolean specifying automatic start of the server ( 0 or 1 ). When on, IBIS will try to launch a PlusServer with the specified configuration (dependent on the PlusServer path being present in the IBIS settings).
* ConnectAuto is a boolean specifying automatic connection to the server ( 0 or 1 ). When on, IBIS will try to connect to the server upon succesful loading of the configuration.
* PlusConfigFile is the name of the PlusServer config file that will be used if StartAuto is set to true. That file must be placed in $HOME/.ibis/PlusToolkit/PlusConfigFiles.

Every tool is described in the Element_n section:
* ToolName is the name of the tool and needs to match the ToolName of the corresponding Associations.
* ToolType is the type of tool and can be one of Camera, UsProbe or Pointer.
* ToolParamFile is a file containing the tool parameters (e.g. the calibration matrix). It will be generated and saved in the ToolParams folder by Ibis if absent.
* ToolModelFile is a file containing the geometry of the model representing the tool.

Every association is described in Element_n section:
* DeviceName (needs to match the Transform or Image Name in the Plus configuration)
* ToolName (needs to match the ToolName given in the Tools section)
* ToolPart is the type of message and can be one of Image, ImageAndTransform, Transform or Video.

# Plus Server Configuration Files

You may find out how to write Plus config files at [Plus applications user manual](http://perk-software.cs.queensu.ca/plus/doc/nightly/user/Configuration.html).