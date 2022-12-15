# Analysis Tools

Open the Analyze dialog box by choosing **Tools > Analysis Tools** from the menu or by clicking the **Analyze** icon from the Main Tool Bar of the VVDViewer GUI.

## Segmenting 3D Objects

Use the **Paint Brush** tab in the Analyze window to select individual objects 9e.g., cells) in your rendered 3D volume.

![Analysis Window, Paintbrush tab](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Analysis_Paintbrush.png?raw=true)

To segment out a cell, follow these steps to create a mask covering the cell:
1. Use the **Select** brush to select a small area, e.g., the soma.
2. Switch to the **Diffuse** brush to select regions that are connected to the original selection. Use the the **Threshold** slider to determine how similar in intensity two pixels have to be to be considered connected. 
3. Inspect the mask to see if it covers all of the volume you want and nothing else.
* If there is a break in the cell mask, switch back to the **Select** brush to select the desired volume.
* If there extraneous volumes are selected, use the **Unselect** brush to remove the selection,

After you have finished selecting the entire object, you can hide it or hide everything else by using Show Only Inside of Mask or Show Only Outside of Mask from the [Pop-up menu](https://github.com/JaneliaSciComp/VVDViewer/wiki/Viewing-and-Manipulating-Volumes-with-VVD-Viewer#workspace-pop-up-menus) in the Workspace panel.

The panels below show an example in which the a cell was segmented out from background fluorescence:

![Segmented LP cell](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Segment_4Stages.png?raw=true)