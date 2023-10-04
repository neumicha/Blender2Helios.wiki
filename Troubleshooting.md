# Troubleshooting

## Blender2Helios doesn't work
Try our example https://github.com/neumicha/Blender2Helios/tree/master/examples/1_classification

This is a very simple scene which shows the capabilities of Blender2Helios.

## Position of the laser scanner
You may struggle with the position of the laser scanner that is automatically set in the Helios file */data/surveys/blender2heliosScene.xml*.

The position the location of the Blender "3D Cursor" which is often accidentally changed by just left-clicking in Blender.

Solutions:
1. Press Shift + C: This resets 3D cursor back to (0,0,0)
2. Press N to open Sidebar. Go to View -> 3D Cursor. There you can define where you want the 3D cursor/laser scanner to be.

Further information: https://github.com/neumicha/Blender2Helios/issues/11#issuecomment-1746659143