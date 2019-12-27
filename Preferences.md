In the Add-On window you can change different parameters for Blender2Helios after selecting it from the list.

* **Helios Base Directory**
The directory containing 'assets' and 'data' directories of Helios. Will be used as target path for the later scene export. The models of your scene will be stored to data/sceneparts within this folder.
* **Scene Name**
Used as the name of your exported Helios scene
* **Use materials**
Whether you want to export the materials of you blender objects. If disabled (and next flag for own materials is also disabled) your objects will just show up black in Helios. However, this does not effect the xyz-data of your laserscans.
* **Use own materials for classification**
When enabled, all materials will be replaced depending on the collection each object belongs to. This allows to create laserscans/point clouds with semantic labels easily. Attention: You have to write a valid materials.mtl manually. [[Collections and Semantic Classification]] shows how to do this.
* **Also write Helios survey file**
Exporting also generates a survey file for Helios. The location of Blenders 3D cursor is used as location for the laser scanner (a default setup with Riegl VZ-400 is used). You may change the generated survey file depending on your use case later.
* **Always override models**
Blender2Helios exports all the objects within the scene. The exported objects are stored in data/sceneparts/[COLLECTION]/[OBJNAME]-[SIZE].obj. While [OBJNAME] is the name of each Object, and [COLLECTION] is the name of the surrounding Blender collection. To allow for a faster export (if this setting is disabled) the [OBJNAME] is cut at the first period (.) and a normalized object size [SIZE] is used. Normalized [SIZE] is always calculated for each object like the scaling in x direction was 1. This convention provides the possibility to 'cache' objects that occur multiple times with different scales or where already exported before. As long as you don't work with too big scenes you can just leave that setting enabled.
If this setting is disabled (faster) you have to manually delete obsolete exported objects from the sceneparts (e.g. you replaced a building in Blender by another object with the same name and same size), otherwise the export will not replace the file.
* **Delete cached Helios scene**
If you already opened a scene with the given scene name, Helios caches trees for faster loading times. After exporting a new scene you usually want Helios to open this newly created scene. If this settings is enabled we delete the Helios tree cache.

![test](https://raw.githubusercontent.com/neumicha/Blender2Helios/master/images/screenshot_Preferences.png)
