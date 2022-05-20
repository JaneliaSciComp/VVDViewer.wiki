# Getting started with VVD

VVD Viewer is an interactive rendering tool for visualizing confocal microscopy data. It combines the rendering of multi-channel volume data and polygon mesh data, allowing the properties of each dataset to be adjusted independently and quickly. The tool is designed for neurobiologists, to better visualize confocal samples stained with fluorescent markers.

## Panels of the VVD User Interface
![VVDviewerGUI](https://github.com/JaneliaSciComp/VVDViewer/blob/images/VVD%20manual%20%5BAutosaved%5D.jpg)

## File Loading and Management
### How to open a file
VVD supports the following file formats for volume data:Supported volume formats; .lsm, .oib/oif, .nrrd, .zip, .tif, n5, .h5j. Mesh; .obj, .swc, .ply

To load data into VVD, drag and drop files into the Workspace panel. 

![Workspace panel](https://user-images.githubusercontent.com/105134786/168444903-32aaa240-d68d-4bc9-ac1f-76c3d0a3c27a.jpg)

### Output Adjustments: Gamma and Brightness

![small GUI 2](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Slide2_small_GUI.jpeg)

These 2D parameters are applied on top of 3D rendered image. The parameters are set independently for each color (RGB).

<img src="https://github.com/JaneliaSciComp/VVDViewer/blob/images/VVD%20manual_2.jpg" height=485 width=343 alt="" align="top">

• Left bar (Gam); Gamma adjustment: 
  - increases visibility of dimmer signals
• Middle bar (Lum); Luminosity (i.e. brightness) adjustment: 
  - increases/saturates brightness of all signals
• Right bar (Eql); Equalization adjustment for High-dynamic range (HDR): 
  - specifically brings dimmer signals to brighter (but this is less useful than Gam/Lum in most cases).
  - this parameter also equalizes 4D brightness (i.e. across timepoints)

Tip:
The 2D parameter values are shared within a group. If you want to use different 2D parameters, drag & drop the volume channel outside of the group to create a new group. 




