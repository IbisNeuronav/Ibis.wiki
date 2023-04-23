#  Introduction

The intention of this manual is to describe the IBIS interface and to give the user examples of simple applications.    
To get a general idea of some IBIS functionality see the short movie [Intraoperative Ultrasound with IBIS demo](http://nist.mni.mcgill.ca/?page_id=473)

The application operates on graphic objects. These are the object types used:
*  Image Object, obtained by loading an image file (.mnc, .nii, .dcm, etc.). It is represented by 3 planes - Sagittal (X Plane) , Coronal (Y Plane)  and Transverse (Z Plane) as shown on Figure 1. 
*  Polydata Object, used to represent 3D structures, usually a surface or a mesh.
*  Camera Object, represents a camera.
*  US Acquisition Object - series of 2 dimensional Image Objects showing images acquired by doing a sweep with the US probe. 
* Points Object consisting of several points, each represented by a sphere in 3D view and a cross with a circle in 2D views.

There are two additional objects:
* Generated Surface - a surface made from Image Object data.
* Landmark Registration Object - used to perform a rigid registration, consists of 2 sets of points. (See [Landmark Registration](https://github.com/IbisNeuronav/Ibis/wiki/Landmark-Registration-in-ibis).)

There are also three system objects that can never be removed:
* World Object - a direct or indirect parent of all the other objects.
* Image Planes Object - an object used to represent Image Objects.
* PRISM Volume Renderer - renders a volume of the selected object.

Together, all the objects loaded or created in IBIS form a "scene". If there are some Image Objects in the scene, one of them is called "Reference Object" (referred to just as Reference later in the document) and it is chosen by the user. The Reference name is displayed in red in the list of objects on the left-side dock. 

# Main Window
When you launch IBIS, the Main Window will pop up. Figure 1 shows an example of a Main Window with an object already in scene.
Main Window consists of a menu bar, a toolbox, 4 views, and the left side dock. Figure 1 shows also an object added to the scene to help understand the GUI. This image is a "Reference" object. The text in red is there to describe the views and their orientation, it will not show in the application.

![IbisMainWindowWithMRI](https://user-images.githubusercontent.com/19712227/81618956-7dac5b80-93b6-11ea-98e5-2cde23098399.png)
    Figure 1. Main Window

## Toolbox Icons 
   
1. Zoom In - all 4 views.
2. Zoom Out -all 4 views.
3. Fit To Window - all 4 views.
4. Expand Selected View - selected view has a red frame around, when expanded, the other views will be hidden.
5. Reset Planes - all the planes will be moved to the initial position.
6. View Front - view the front of the Reference.
7. View Back - view the back of the Reference.
8. View Right - view the right-side of the Reference.
9. View Left - view the left-side of the Reference.
10. View Bottom - place the camera under the Reference.
11. View Top - place the camera above the Reference.
12. Cursor Position - shows cursor coordinates in image space. The orange cross over the object in all views represents the cursor.

## Menus and Related Actions

### File Menu
![ibisfilemenu](https://user-images.githubusercontent.com/19712227/81702610-85f9aa80-9439-11ea-8e53-7427c1d58dd9.png)    
    Figure 2. File Menu

The File Menu lists the operations that can be done on files - opening, saving, etc.

### Open Files
![ibisOpenFile](https://user-images.githubusercontent.com/19712227/81707320-919ba000-943e-11ea-8198-17473b2518e5.png)     
    Figure 3. Open File Dialog

Selecting  File Menu-> Open File, will show the dialog above.  Clicking on the "..." button will allow you to browse for the file.
A drop down list shows all the possible objects that accept children. The default parent is the World Object. If you open a label image, you will need to check the appropriate box.

### New Object
![ibisFMNewObj](https://user-images.githubusercontent.com/19712227/82356471-9bd71480-99d1-11ea-81be-a86bfb3feb7a.png)    
    Figure 4. New Object

File Menu -> New Object, will present you with a choice of object to create. Point Set will create an object that allows you to select points using mouse. Generate Surface will show only if your currently selected object is an image and will let you create a corresponding surface that will show a 3D view. A Landmark Registration object will create an object consisting of 2 point sets used to perform a rigid registration of the object in the world system. See [Landmark Registration](https://github.com/IbisNeuronav/Ibis/wiki/Landmark-Registration-in-ibis).

### Generate

![ibisFMgenerate](https://user-images.githubusercontent.com/19712227/82364049-bf538c80-99dc-11ea-8a0b-6acca4af8c1d.png)    
    Figure 5. Generate

File Menu -> Generate, will let you generate a surface of the currently selected label volume. It will be grayed-out if the selected object is not a label.

### Export 

This is only available if the currently selected object can be exported to a file. Surfaces are exported as  VTK (.vtk) files. Images are exported as MINC2 (.mnc) files, acquisitions are exported as series of MINC2 (.mnc) files. Landmark Registration is exported as an MNI tag (.tag) file.
 
### Import

![ibisFMImport](https://user-images.githubusercontent.com/19712227/82365739-10fd1680-99df-11ea-9d5f-6edb946a34f2.png)    
    Figure 6. Import

Two types of objects can be imported - previously saved US Acquisition or Camera object.

### Save Scene

All the objects represented in IBIS application form a _scene_. This scene can be saved for later viewing. All  objects in the scene will be saved together with their properties (position, color, etc.) in a user selected directory.  The scene properties are describe in the file scene.xml. Do not edit this file manually. Selecting Save Scene repeatedly will overwrite the previously saved scene.

### Save Scene As

Use this option when you want to save a scene without overwriting the last one saved. It provides the option to select a different directory for saving, leaving the previously saved scene intact.

### Load Scene

Use this option to load a previously saved scene. Select scene.xml file when prompted. If there are any objects already in the scene, you will be asked to confirm removal of that object.

### New Scene

Choosing this option will let you to remove all the objects currently in the scene.

### Exit

Quits the application instantly.

## Settings Menu

This menu is used to control hardware configuration and to set paths to frequently used applications or directories.
IBIS is communicating with external devices using [Plus Toolkit](https://plustoolkit.github.io/). The first thing to do is setting the path to Plus Server using option Preferences.

![ibisSettingsMenu](https://user-images.githubusercontent.com/19712227/83803541-c506ce80-a67a-11ea-9e88-d8f899d8c2ea.png)    
    Figure 7. Settings Menu

### IGSIO Config File

Selection of the configuration file that describes tracking tools used in the scene.

![ibisigsiosettings](https://user-images.githubusercontent.com/19712227/83804059-8e7d8380-a67b-11ea-8b0a-23bb084db92d.png)    
    Figure 8. IGSIO Configuration File

The pull down list contains all the configurations file from the directory ~/.ibis/IbisConfig/PlusToolkit/IbisPlusConfigFiles.
Select the one that corresponds to your tracking tools and click on Apply.
You may check the box "Automatically start last config" if you want to use it in the next IBIS session.

### Preferences

Selecting Preferences will present a dialog allowing the user to set the PlusServer executable, the path to the MINC tools directory, or any other path or executable file that has to be configured for IBIS to work.

![ibispref](https://user-images.githubusercontent.com/19712227/83805384-cab1e380-a67d-11ea-8044-369353803c80.png)    
    Figure 10. Preferences

Clicking on "..." button will allow you to select a path or an executable in the file browser.

## View Menu

Lets look at Figure 1 again. It contains one image in the scene - the Reference. All the actions in the View menu will place that object in a specific way on the scene. If there are other scene objects related to Reference (e.g., children objects)
they will move together with Reference. 

![ibisviewmenu](https://user-images.githubusercontent.com/19712227/84052979-47dfa000-a97f-11ea-97c1-11612717cc66.png)    
    Figure 11. View Menu

*  X Plane - show Sagittal plane in 3D view.
*  Y Plane - show Coronal Plane in 3D view.
*  Z Plane - show Transverse plane in 3D view.
*  View All Planes - show all 3 planes in 3D view.
*  Hide All Planes - remove all planes from 3D view.
*  View Front - view the front of the Reference.
*  View Back - view the back of the Reference.
*  View Right - view the right-side of the Reference.
*  View Left - view the left-side of the Reference.
*  View Bottom - place the camera under the Reference.
*  View Top - place the camera above the Reference.
*  Reset Planes - put all the planes in the initial position.
*  Full screen - Expand the selected view (the one with the red frame).

## Plugins Menu

This menu lists all the plugins that have been enabled during the process of building IBIS.

![ibisplugins](https://user-images.githubusercontent.com/19712227/83813197-ea033d80-a68a-11ea-9ae8-f19b09094885.png)   
    Figure 12. Plugins.

To use one of the plugins select it on the list.


## Help Menu

![ibishelpmenu](https://user-images.githubusercontent.com/19712227/84052966-431aec00-a97f-11ea-9e3c-c4f6b2858e8b.png)    
    Figure 13. Help

The Help menu contains 2 items: "About" and "About Plugins".

### About

Shows application name and version.

![ibisabout](https://user-images.githubusercontent.com/19712227/83813722-efad5300-a68b-11ea-8add-84e0ddec67b0.png)    
    Figure 14. About

### About Plugins

Shows all the IBIS plugins.

![ibisaboutplugins](https://user-images.githubusercontent.com/19712227/83813908-529eea00-a68c-11ea-9960-d7cba8077266.png)    
    Figure 15. About Plugins.

## Left Side Dock

The left side dock describes elements of the scene. It consists of 3 parts:
* Tracking tools and their status.
* A list of objects in the scene.
* Settings and parameters of the object selected in the list.

### Tracking Tools and Status

Placed on the top of the left dock, it shows the list of tracked tools and their status.

![tracksettings](https://user-images.githubusercontent.com/19712227/84268118-29031a00-aaf5-11ea-9418-4a5ffc02fbf4.png)    
    Figure 16.

Clicking the "Navigation" checkbox will allow you to see the current pointer position in all views.
Clicking the button "S" will show a snap shot of the transformation matrix  of the tool.

### Objects Tree

The Objects Tree shows the hierarchy of objects in the scene. All the objects are either direct, or indirect children, of the World Object. You may manipulate user added objects changing their parents or removing them from the scene. Right-clicking on an object may pop up a context menu, this depends on the type of the selected object. Left-clicking on the checkbox on the left side of the object will hide or show the object in view. Double clicking on the object name will allow you to change its name.

![objlist](https://user-images.githubusercontent.com/19712227/84283542-1d215300-ab09-11ea-83a6-019bf87ba705.png)    
    Figure 17.

1. Delete the selected object.
2. Add a transform as a child of the selected object.
3. Add a transform to all children of the selected object.
4. Add a transform as a parent of the selected object.

### Object Settings

This part of the left dock shows the settings and properties of the selected object.
We will show the Image Planes settings as an example.

![ldimpl](https://user-images.githubusercontent.com/19712227/84290210-6675a080-ab11-11ea-87d8-5ff0be2b2f32.png)    
    Figure 18.

Here you may decide which planes to show in the 3D view, set the interpolation type and slice thickness as well as configure the Image Mixer.

# Example 1 

Clone the example repository [Ibis Example Data](https://github.com/IbisNeuronav/IbisExampleData.git) into IbisExampleData directory. (This requires git-lfs to be installed first, see [readme](https://github.com/IbisNeuronav/IbisExampleData/blob/master/README.md).)     
Start IBIS, you will get a Main Window as on Figure 19.

![MWbegin](https://user-images.githubusercontent.com/19712227/85049023-2b531d00-b162-11ea-802e-d83bb157ebac.png)    
    Figure 19.

As there are no objects on the scene yet, you may play with World settings only and see how they change the views.
We suggest setting the background color of all windows to different than black, Image Planes will show better later. Notice, that currently selected view has a red frame around.    
    
Go to File -> Open File, click browse button "..." and find fred.mnc from IbisExampleData/IbisGettingStarted directory. Click OK. You just created an Image Object which shows in all views, see Figure 20.

![MWfred](https://user-images.githubusercontent.com/19712227/85051460-85a1ad00-b165-11ea-95f9-de87a52ddc21.png)    
    Figure 20.

As there is only one Image on the scene, it automatically becomes the Reference. It's name is displayed in red on the object list in the left panel.    
You may now check how other controls in the Main Window are changing the views. Select Image Planes and show and hide image planes in 3D view. Show all planes in 3D and then try standard views from the tool box. 
    
Click on one of the 2D views, while keeping the left mouse button pressed, move the cursor around to see how the image is changed in other views. Pressing the left button and moving mouse in the 3D view will rotate the image.     
Pressing the right button and moving the mouse up and down will zoom the image up or down.     
In the 3D view hold control and click on one of the planes, moving the mouse will move the plain.    

When you select an object from the object list, it's settings are shown in the left side panel. The settings may consist of few tabs. In the case of Image Object you get three tabs - Properties, Volume and Transform.

We may now generate a surface of the object. Select fred.mnc on the object list. Select File -> New Object -> Contour Surface. You will see a new object on the object list with its settings in the left panel and you will see a surface in the 3D view. Open the tab "Surface". You will see a histogram of the image data and using the slider at the bottom you may find the best contour value to create the surface. Click on "Apply" to update the surface, see Figure 21.

![ibissurf](https://user-images.githubusercontent.com/19712227/86931676-5fd54b80-c106-11ea-9597-a6be6ca6ef39.png)   
    Figure 21.

Click File ->Save Scene and follow the instructions.

# Example 2

Click on File -> Load Scene. Find the directory where the scene was saved in Example 1. Click on  scene.xml.
We may now prepare the registration of the Reference. To learn more about registration in IBIS see [Landmark Registration](https://github.com/IbisNeuronav/Ibis/wiki/Landmark-Registration-in-ibis). Select File -> New Object -> Landmark Registration Object.
"Landmark Registration" will appear on the object list. Click on fred.mnc and holding left mouse button pressed move fred.mnc on top of Landmark Registration; fred.mnc is now a child of Landmark Registration Object and any transform applied to the latter object will be apply to it. Using Shift + left mouse button select few points either on the surface or on Reference in 2D views.  See Figure 22.

![ibisreg1](https://user-images.githubusercontent.com/19712227/86933878-0c183180-c109-11ea-980e-ef2c45321204.png)   
    Figure 22.
 
As we still have only one set of points neither Fiducial Registration Error (FRE) nor Root Mean Square (RMS) can be computed. Now we would have to acquire the second set of points using a tracked pointer. For the purpose of the tutorial, we will instead import one of the previously acquired set of points. Click on "Import", then on Register. You will see that the image in 3D is now placed in the world coordinates system and FRE and RMS are displayed. See Figure 23.

![ibisreg2](https://user-images.githubusercontent.com/19712227/86937485-4daadb80-c10d-11ea-9fb9-710ff019cd55.png)    
   Figure 23.

The information about points coordinates may be found in "Details", Figure 24. Tag size will change the size of the point in 3D view.

![ibisregdetails](https://user-images.githubusercontent.com/19712227/86939939-315c6e00-c110-11ea-9647-3b543e5f5a29.png)    
    Figure 24. 

Clicking now on File ->Save Scene will overwrite the previously saved scene. If you don't want to do it select File ->Save Scene As and follow the instructions.


# Other Examples
Directory IbisxampleData contains some more advanced scenes. BrainScene shows brain data together with a US acquisition and a volume reconstrucrted from that acquisition. Spine scene shows spine data and acquisition.






















