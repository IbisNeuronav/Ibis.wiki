We use two sets of configuration files. One set **IbisPlusConfigFiles** consists of files read by IBIS, the other one **PlusConfigFiles** of files read by Plus Server. All configuration files are in XML format.

# IBIS Configuration Files 
IBIS configuration files are stored in $HOME/.ibis/PlusToolkit/IbisPlusConfigFiles. They contain 3 sections: Servers, Tools and Association. Image 1 shows an example of such configuration file.

![configibis](https://user-images.githubusercontent.com/19712227/133125494-83cffc18-4453-4e8b-9a1d-7cbbbe1b0594.png)

            Image 1.

Lines 3 to 13 form Servers section, in this case the sever is on the same computer as IBIS.

Line 5 declares the number of available servers.

Every server is described in Element_n
 section:
* server name
* address IP
* port number
* automatic start of the server ( 0 or 1 )
* automatic connection to the server( 0 or 1 )
* name of the Plus Server config file, that file must be placed in $HOME/.ibis/PlusToolkit/PlusConfigFiles

Lines 14 to 20 describe tools used by IBIS, in our case WebCam is the only tool used.

Line 15 declares the number of used tools.

Every tool is described in the Element_n section:
* tool name 
* tool type ( Camera, UsProbe or Pointer )

Lines 21 to 28 describe Association section.

Line 22 declares the number of defined associations.

Every association is described in Element_n section:
* device name
* tool name
* tool part 

# Plus Server Configuration Files

You may find out how to write Plus config files at [Plus applications user manual](http://perk-software.cs.queensu.ca/plus/doc/nightly/user/Configuration.html).