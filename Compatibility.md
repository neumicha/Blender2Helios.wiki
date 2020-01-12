Blender2Helios works with Blender 2.8x versions.

It was tested with Blender 2.81a running on Ubuntu 18.04.

**Known issues**
* Blender <2.80: Blender 2.7x versions are not compatible with Blender2Helios. With Blender 2.8 a new API was introduced. We only support the new syntax.
* Blender <2.81: Blender version 2.80 contained a bug (https://developer.blender.org/D5479) where exporting a mesh without geometry will result in an error. `RuntimeError: Error: Mesh 'sphere' is outside of main database and can not be removed from it` This may happen sometimes bigger scenes. You should use 2.81 or newer.