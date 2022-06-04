
VVD Viewer is an interactive rendering tool for visualizing confocal microscopy data. It combines the rendering of multi-channel volume data and polygon mesh data, allowing the properties of each dataset to be adjusted independently and quickly. The tool is designed for neurobiologists, to better visualize confocal samples stained with fluorescent markers.


# Parts of the VVD User Interface
![](https://github.com/JaneliaSciComp/VVDViewer/blob/images/GUI_areas.png?raw=true)


1. Main Tool Bar
2. Workspace Panel
3. Record/Export Panel
1. Output Adjustment Panel
5. Depth Adjustment Slider
6. Render View Settings
7. Render View Window
8. Rotation
9. Channel Properties
10. Zoom Slider
11. Clipping Panes Panel



# File Loading and Management
## Opening Files
VVD accepts volume data in the following file formats: .lsm, .oib/oif, .nrrd, .zip, .tif, n5, .h5j. Mesh; .obj, .swc, .ply

To load data into VVD, drag and drop files into the **Workspace** panel in the upper left corner of the windwo. 

![](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/baa2331d3339d46f4dcaf5b89d9be9b28fbdb595/Workspace%20panel.jpg)

Alternatively, select **Open Volume** from the **File** menu.

## Changing How Data Are Displayed

### Selecting which data are displayed in the **Render View** window
You can hide or reveal different channels or groups by double-clicking on the lightbulb next to the item in the **Workspace** panel. When lightbulb is black, channel/group is hidden. In the example below, only the red and blue channels of Group 1 are displayed in the **Render View**.


![](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Workspace%20window.png?raw=true)


### Adjusting Image Gamma and Brightness

These 2D adjustments are made in the **Output Adjustment** panel and are applied on top of a 3D rendered image. The parameters are set independently for each color (RGB).

The 2D parameter values are shared within a group of images. If you want to use different 2D parameters, drag & drop the volume channel outside of the group to create a new group. 

![small GUI 2](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Slide2_small_GUI.jpeg)

Three parameters can be adjusted:

**Gamma(Gam):** Left slider. This can be used to increase the visibility of dimmer signals

**Luminosity (Lum):** Middle slider. This adjusts the brightness of all signals

**Equalization (Eql):** This makes dimmer signals  brighter, but it is less useful than Gam/Lum in most cases. It can also be used to equalizes brightness across time points in 4D data sets.

Alternatively, select **Easy Mode** to adjust all parameters at once.

<img src="https://github.com/JaneliaSciComp/VVDViewer/blob/images/VVD%20manual_2.jpg" height=485 width=343 alt="" align="top">


