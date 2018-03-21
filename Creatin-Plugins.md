There are 2 basic types of plugins - tool plugin and object plugin. Object plugin is used to create a scene object, tool plugin to provide some functionality.  
To better understand how plugins are created, go to the directory IbisPlugins and investigate its content. 
E.g. LandmarkRegistrationObject is an object plugin, ImageFilterPlugin is a tool plugin.

Plugins may depend on other plugins. Take ImageFilterPlugin as example of a plugin that does not depend on other plugin or USManualCalibration es example of a plugin that does.  

1. Create a subdirectory PluginName in the directory IbisPlugins 
2. Go to directory PluginName
3. Create file declare-plugin.cmake with the following line:

	not dependent on other plugin:

	DeclarePlugin( PluginName NO DESCRIPTION "plugin description" )

	depending on OtherPlugin:

	DeclarePlugin( PluginName NO DEPENDS OtherPlugin DESCRIPTION "description" )

	Use "YES" instead of "NO" if you want your plugin to be build by default.

4. Create class PluginNamePluginInterface. You have to derive it either from ToolPluginInterface or from 
   ObjectPluginInterface. Check the headers to see which pure virtual functions you need to override.
5. Create CmakeLists.txt, see how it is done in existing plugins

	set( PluginSrc pluginnameplugininterface.cpp ... )

	set( PluginHdr pluginnameplugininterface.h ... )

	set( PluginHdrMoc ... )

	set( PluginUi *.ui )

	DefinePlugin( "${PluginSrc}" "${PluginHdr}" "${PluginHdrMoc}" "${PluginUi}" )

If you want to develop a private plugin, create a subdirectory IbisPluginsExtra in directory ibis and put your plugin in IbisPluginsExtra.