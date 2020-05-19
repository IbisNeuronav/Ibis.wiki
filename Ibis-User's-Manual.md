## _Work in progress_.
In the manual we intend to describe the interface and give the user simple application examples.

# Main Window
When you launch **ibis**, the Main Window will pop up. The image no. 1 shows that window with an object already in scene. Main Window consists of menu bar, toolbox, 4 views, and left side dock. Image no. 1 shows also an object added to the scene to help understand the GUI. Text in red is there to describe the views and their orientation, it will not show in the application.

![IbisMainWindowWithMRI](https://user-images.githubusercontent.com/19712227/81618956-7dac5b80-93b6-11ea-98e5-2cde23098399.png)
    Image 1. Main Window

## Toolbox Icons 
   
1. Zoom In - all 4 views.
2. Zoom Out -all 4 views.
3. Fit To Window - all 4 views.
4. Expand Selected View - selected view has a red frame around, when expanded, the other views will be hidden.
5. Reset Planes - all the planes will be moved to the initial position.
6. View Front - place object facing the the camera.
7. View Back - place object back to the camera.
8. View Right - place object right side to the camera.
9. View Left - place object left side to the camera.
10. View Bottom - place object bottom to the camera.
11. View top - place object top to the camera.
12. Cursor Position - shows cursor coordinates in image space. The orange cross over the object in all views represents the cursor.

## Menus and Related Actions

### File Menu
![ibisfilemenu](https://user-images.githubusercontent.com/19712227/81702610-85f9aa80-9439-11ea-8e53-7427c1d58dd9.png)    
    Image 2. File Menu

File Menu lists the operations that can be done on files - opening, saving, etc.

### Open Files
![ibisOpenFile](https://user-images.githubusercontent.com/19712227/81707320-919ba000-943e-11ea-8198-17473b2518e5.png)     
    Image 3. Open File Dialog

Selecting  FIle Menu-> Open File will show the dialog above.  Clicking on "..." button will allow you to browse for the file.
Drop down list shows all the possible objects that accept children. The default parent is the World Object. If you open a label image, you need to check the appropriate box.

### New Object
![ibisFMNewObj](https://user-images.githubusercontent.com/19712227/82356471-9bd71480-99d1-11ea-81be-a86bfb3feb7a.png)    
    Image 4. New Object

File Menu -> New Object will present you with the choice of object that you might create. Point Set will create an object that will allow you to select points using mouse. Generate Surface will show only if your currently selected object is an image and will let you create a corresponding surface that will show in 3D view. Landmark Registration object will create an object consisting of 2 points sets used to perform a rigid registration of the object in the world system. See [Landmark Registration](https://github.com/IbisNeuronav/Ibis/wiki/Landmark-Registration-in-ibis).