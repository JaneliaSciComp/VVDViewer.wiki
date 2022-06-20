
VVD Viewer is an interactive rendering tool for visualizing confocal microscopy data. It combines the rendering of multi-channel volume data and polygon mesh data, allowing the properties of each dataset to be adjusted independently and quickly. The tool is designed for neurobiologists, to better visualize confocal samples stained with fluorescent markers.


# Parts of the VVD User Interface
![](https://github.com/JaneliaSciComp/VVDViewer/blob/images/GUI_areas.png?raw=true)


1.  **Main Tool Bar**: Lets you open files, projects, meshes, analysis window, etc.
2.  **Workspace Panel**: Lets you [select which channels](#Selecting-which-data-are-displayed-in-the-Render-View-window) to show in the Render View window.
3.  **Record/Export Panel**:
4.  **Output Adjustment Panel**: Lets you [adjust brightness and contrast](#Adjusting-Image-Gamma-and-Brightness) for each channel.
5.  **Depth Adjustment Slider**: 
6.  **Render View Settings**:
7.  **Render View Window**: The 3D image appears here. You can [zoom](#Zooming-In-and-Out), [rotate](#Rotating-3D-images), or [reposition](#Repositioning-image-in-Render-View-panel) the image using the mouse and command key.
8.  **Rotation Slider**: Lets you [rotate](#Rotating-3D-images) the image in the Render View window.
9.  **Channel Properties**:
10. **Zoom Slider**: Lets you [zoom](#Zooming-In-and-Out) in on the image in the Render View window.
11. **Clipping Panes Panel:**



# Opening Files
VVD accepts volume data in the following file formats: .lsm, .oib/oif, .nrrd, .zip, .tif, n5, .h5j. Mesh; .obj, .swc, .ply

To load data into VVD, drag and drop files into the **Workspace** panel in the upper left corner of the windwo. 

![](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/baa2331d3339d46f4dcaf5b89d9be9b28fbdb595/Workspace%20panel.jpg)

Alternatively, select **Open Volume** from the **File** menu.

# Changing How Data Are Displayed

## Selecting which data are displayed in the **Render View** window
You can hide or reveal different channels or groups by double-clicking on the lightbulb next to the item in the **Workspace** panel. When lightbulb is black, channel/group is hidden. In the example below, only the red and blue channels of Group 1 are displayed in the **Render View**.


![](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Workspace%20window.png?raw=true)

## Choosing How Channels Are Combined

Use the radio buttons at the top of the Render View Panel to determine how channels are displayed:

![Left side of Render VIew toolbar](https://github.com/JaneliaSciComp/VVDViewer/blob/images/RenderViewLeft_left.png?raw=true)

* **Layered:** Channels are layered on top of each other, obscuring lower channels
* **Depth:** Channels are rendered according to their depth values, geometrically correct
* **Composite:** Channels are rendered individually and then blended, so deeper features can be seen


## Adjusting Image Gamma and Brightness

These 2D adjustments are made in the **Output Adjustment** panel and are applied on top of a 3D rendered image. The parameters are set independently for each color (RGB).

The 2D parameter values are shared within a group of images. If you want to use different 2D parameters, drag & drop the volume channel outside of the group to create a new group. 

![small GUI 2](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Slide2_small_GUI.jpeg)

Three parameters can be adjusted:

**Gamma(Gam):** Left slider. This can be used to increase the visibility of dimmer signals

**Luminosity (Lum):** Middle slider. This adjusts the brightness of all signals

**Equalization (Eql):** This makes dimmer signals  brighter, but it is less useful than Gam/Lum in most cases. It can also be used to equalizes brightness across time points in 4D data sets.

Alternatively, select **Easy Mode** to adjust all parameters at once.

<img src="https://github.com/JaneliaSciComp/VVDViewer/blob/images/VVD%20manual_2.jpg" height=485 width=343 alt="" align="top">

## Zooming In and Out

You can zoom in or out on the image in the Render View panel by: 
* Using the slider on the right side of the Render View panel
* Clicking and Dragging on the Render View panel using the right mouse button 
* Using the mouse scroll wheel when cursor is on Render View panel
* Typing a zoom amount in the box at the bottom of the Zoom slider

![Zoom slider](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Zoom.png?raw=true)

The percent zoom is shown in a box at the bottom of the Zoom slider. 

You can set the current zoom level as the default by clicking "Save as Default" under the Zoom slider. You can then return to that zoom level by clicking the "Reset" button.

## Rotating 3D images

You can rotate the 3D image by:
* clicking the left mouse button and dragging with the cursor positioned on the image
* using the X, Y, and Z sliders at the bottom of the Render View window
* typing numbers into the X, Y, and Z boxes at the bottom of the Render View window

To return to the original position, click "Reset to 0" to the left of the X, Y, and Z sliders.

![Rotation sliders](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Rotation.png?raw=true)

## Repositioning image in Render View panel

To drag the image in the Render View window, hold down the Command key and left mouse button while dragging cursor on the panel.


