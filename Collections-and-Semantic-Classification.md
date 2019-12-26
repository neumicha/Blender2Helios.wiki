To create point clouds with class labels in Helios we exploit Helios ability to work with different materials.

When you set the 'Use own materials for classification' setting in [[Preferences]], Blender2Helios automatically injects code to the exported object files. This code tries to load a material library file called 'materials.mtl'. Each object the gets a special material depending on the collection the object belongs to.

![Blender Collections](https://raw.githubusercontent.com/neumicha/Blender2Helios/master/images/screenshot_Collections.png) 

The image show a typical setup. All objects within 'Ignore' are not exported. You can use this for lights, cameras, etc.
All other collections are used as class labels. For instances gets every object within the 'Buildings' collection a material called 'Buildings' and each object in 'Cars' the 'Cars' material. These materials need to be defined manually.

To do this, create a 'materials.mtl' file in data/sceneparts. The following lines provide a small example how this file can look like:


> newmtl Buildings  
> Ka 0 0 1  
> helios_classification 1  
>   
> newmtl Cars  
> Ka 1 0 0  
> helios_classification 2

This will result in all buildings being blue with a Helios classification of 1. This class is additionally output with each laser scan that is taken with Helios. In the current update this class label is the last number returned with each 3d point in Helios