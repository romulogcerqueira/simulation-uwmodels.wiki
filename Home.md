# Welcome to the simulation-uwmodels wiki!
In these wiki, we will show how to add OSG objects in the underwater scene, and how to configure, positiony and modify model properties to get differents behavior on sonar simulator.

**The tutorial was developed on UBUNTU 16.04.**

Before start the tutorial is needed install:
1. Full Sonar Simulation |
`TODO: command to install simulation`
2. Blender 3D editor | 
`apt install blender`

Installed the tools previously, now you are ready to to create your owner object.
First, we will make a simple OSG object. Second, we will add the object in the underwater scene, set position and direction in world file. The last step we will add some material properties to the object.

## 1. Create a OSG model
To start, we will create the folder that will contain all object data.
1. Go into folder that ran `sonar_simulation-buildconf` and execute on terminal:

`$ cd simulation/uwmodels/sdf`

2. The folder _sdf_ must contain a folder with the object name. Here we will create a folder called **monkey**.

`$ mkdir monkey`

3. In _monkey_ folder we will create two files: **model.config and model.sdf**. The model.config file has information about the author, object name, sdf version and object description. The model.sdf has the geometric and phisicy information about the object, like the geometric mesh, collision mesh, intertia, mass etc. To create these files should execute the follow commands:



We will create a simple mesh with open source Blender editor.
1. Open Blender editor, and remove the initial objects (light, camera and cube).
TODO -> ADD IMAGE blender_000.png
2. Go to bottom bar, press **Add -> Mesh -> Monkey**.
TODO -> ADD IMAGE blender_001.png
3. Press **n** to show object location and scale edit menu. Select the monkey head, after **set location X,Y,Z -> 0,0,0, and the scale to 2 in XYZ dimensions**.
TODO -> ADD IMAGE blender_002.png

## 2. Add object in world file

## 3. Add propertie

