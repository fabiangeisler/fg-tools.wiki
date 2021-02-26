# The commands

This page should give you an Overview of the individual commands, that are currently available in the FG-Tools menu.

## Smart Open

Just like the regular open dialog, but after you opened a file the script will search for a "workspace.mel" and 
set the current Maya project to it.

If you hold "shift" and click on the menu item a dialog will pop up and ask you  
if you want to reload the current scene. If you click yes Maya will do exactly that.  
This is useful as a kind of "super-undo", when the regular undo just does not work or  
when it is actually faster to reload the whole scene than to undo 50 steps.

## Save Incremental

Save a new version of the currently open scene by incrementing the last number in the currently open file.

## Save Snapshot

Save a snapshot from the viewport in your current render folder.

## Open Scene Folder

Open the folder where the currently open scene lives in.

## Open Render Folder

Open the folder that is defined as "images" in the workspace.

## Open Texture Folder

Open the folder that is defined as "Source images" in the workspace.

## Select Triangles

Select triangles from all selected polygon objects. If there are any triangles then the selection mode will  
be switched to "face selection". If not it will stay at "object selection".  
All of the selection scripts work this way, so you can quickly  
click through them individually to find "bad" geometry.

## Select N-Gons

Select n-gons from all selected polygon objects.

## Select Lamina Faces

Select lamina faces from all selected polygon objects.

## Select Non-Manifold Vertices

Select non-manifold vertices from all selected polygon objects.

## Select UV-Seams

Select UV-seams from all selected polygon objects.

Note: This can be very slow on high polygonal objects.

## Select Hard Edges

Select hard edges in polygon objects you selected.


## Spherify

Move all selected components to equal distance.

## Move Components to X-Axis/ Y-Axis/ Z-Axis

Move all selected components so they are aligned on the specified axis.

## Assign Default Shader

Assign the default shader "lambert1" to all selected objects.

## Toggle X-Ray

Toggle X-Ray display in the viewport on all **selected** objects. 
Normally the X-Ray view does only work on all objects in the scene.  
But this script lets you choose individually.

## Copy/Paste Pivot

Copies the pivot from one object to another.

## Pivots to WorldCenter

Moves the pivots of all selected objects to the world-center.

## Pivot to Selection

Moves the pivot to the middle of the selected components.

## Pivot to Bottom

Moves the pivot to the center of the combined bounding box. 
Except the y-axis which will be at the bottom of the bounding box