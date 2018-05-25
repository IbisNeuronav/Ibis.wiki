# Warning: page under construction!!!
It is now possible to connect Ibis to the [Plus Toolkit](https://plustoolkit.github.io/) to capture images and the transform of tracked tools from a large number of devices.
# Building Plus support
For the moment, the SuperBuild process in Ibis doesn't take care of building the necessary dependencies for Plus and Plus Support is not built by default in Ibis. 
# Using Plus with Ibis
Ibis can simultaneously connect to multiple plus servers. The servers can be running on the same machine, in which case they can be started and connected to automatically when Ibis starts or they can be running on a different machine and optionally connected to automatically when Ibis starts.

For the moment, Ibis relies on a series of configuration files located in `<Home Directory>/.ibis/PlusToolkit` to interact with PlusToolkit: 
* plus-toolkit-paths.txt : contains a list of path where Ibis will look for PlusServer
* IbisPlusConfigFiles (dir): contains a specification of tools to instantiate in Ibis, PlusServers to start and/or connect to and association between devices exported by Plus servers and Ibis tools attributes (mainly images and transforms for now)
* PlusConfigFiles (dir): PlusServer config files that can be used to start local PlusServers Ibis in connecting to.
* CADModels (dir): CAD models that may be used by xml files in PlusConfigFiles
* Images (dir): Images that may be used by xml files in PlusConfigFiles 

# A basic example
todo: put example IbisPlus config file and Plus config file to start a simulator session