
# Parts of the VVDViewer User Interface

By default, VVD Viewer displays the following panels and toolbars:

![](https://github.com/JaneliaSciComp/VVDViewer/blob/images/GUI_areas.png?raw=true)


1.  [**Main Tool Bar**](#Main-Tool-Bar): Lets you open files, projects, meshes, analysis window, etc.
2.  **Workspace Panel**: Lets you [select which channels](#Selecting-which-data-are-displayed-in-the-Render-View-window) to show in the Render View window. Right-clicking on a channel in the Workspace panel reveals a [pop-up menu](#Workspace-Pop-Up-Menus) with several additional visualization tools. The tools in the [Workspace toolbar](#Workspace-Toolbar-Tools) are used to select 3D objects, such as individual cells, in the rendered image. 
3.  **Record/Export Panel**: Lets you [record and export movies](#Recording-and-Exporting-movies).
4.  **Output Adjustment Panel**: Lets you [adjust brightness and contrast](#adjusting-2d-image-brightness-and-contrast) for each channel.
5.  **Depth Attenuation Slider**: Lets you [make deeper signals darker](#Making-Deeper-Signals-Darker).
6.  **Render View Settings**: Lets you choose [how channels are combined](#Choosing-How-Channels-Are-Combined-in-the-Render-View-Panel), [change background color](#Changing-Background-Color) of image, add a [legend](#Adding-a-Legend), [save the image](#Exporting-Render-View-Image) as a .tif file, and more.
7.  **Render View Window**: The 3D image appears here. You can [zoom](#Zooming-In-and-Out), [rotate](#Rotating-3D-images), or [reposition](#Repositioning-image-in-Render-View-panel) the image using the mouse and command key.
8.  **Rotation Slider**: Lets you [rotate](#Rotating-3D-images) the image in the Render View window.
9.  **Channel Properties**: Allows you to [Adjust Properties](#Adjusting-3D-Channel-Properties) of the channel selected in the **Workspace** panel. You can change the color of the channel, adjust brightness and contrast, add a scale bar to the image, etc.
10. **Zoom Slider**: Lets you [zoom](#Zooming-In-and-Out) in on the image in the Render View window.
11. **Clipping Planes Panel:**: Lets you [clip](#Clipping-Planes) 3d objects along given planes. This can be used, for example, to view individual slices of a stack.

=> You can open and close panels using the drop-down list that appears when you press the **Show/Hide UI panels** button on the Main Tool Bar.


# Main Toolbar

![Main tool bar](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/a10a5d5ce5d9fb60fb11df0f9892b6f49c6af788/MainToolBar_alone.png)

From the **Main Tool Bar** you can:

• **Open Volume** data, e.g., image stacks

• **Open Project** previously saved in VVDViewer (.vrp files)

• **Save Project** with the current rendering settings

• Create **New View** of data by opening a new rendering window, allowing side-by-side comparisons 

• **Show/Hide UI panels** so only the panels you are using are showing. The Render View window may become larger if unused panels are closed.

The panels checked below are shown in the image at the top of this screen:

![Show/Hide UI](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/7d6225b3bb691b32ee6c46a1e418f6ba24493cec/Show_Hide_UI.png)


• **Open Mesh** file (.obj, .swc, .ply)

• Open **Analyze** panel for doing 3D segmentation, volume calculations, and measurements

• Use **PlugIns** for using Neuron Annotator, NBLAST, and Fiji in VVDviewer. Please contact Hideo  (otsunah@janelia.hhmi.org) for support

• Open **Settings** window.






# Opening Files

VVDViewer supports 3D and 4D datasets. You can load image slices (tif), image stacks (tif stack, nrrd, h5j, czi, lsm, oib, oif), meshes (obj, swc, ply) and chunked resolution pyramids (vvd, n5).

To load data into VVD, do one of the following:

Drag and drop files into the **Workspace** panel in the upper left corner of the window. 

![](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/baa2331d3339d46f4dcaf5b89d9be9b28fbdb595/Workspace%20panel.jpg)

Click "Open Volume". "Open Project", or "Open Mesh" on the **Main Tool Bar**. 

Or select "Open Volume", "Open Project", or "Open Mesh" from the dropdown **File** menu.

## Additional Options for Opening Sequential Images
If you are opening an image z-stack, make sure all files are in a single folder and the filenames end with sequential numbers, e.g. Image01.tif, Image02.tif, etc. After choosing "Open Volume" from the **Main Tool Bar** or **File** menu, select the first image and the stack, click the **Options** button, select "Read a sequence as Z slices", and then click **Open**.

![Open Options Dialog box](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Open_options.png?raw=true)

If you are opening a time series, follow the steps above,  and select "Read a sequence as time series"

You can also choose to compress data or remove blank images using the Additional Options dialog box.


# Changing How Data Are Displayed

## Selecting which data are displayed in the **Render View** window
You can hide or reveal different channels or groups by double-clicking on the lightbulb next to the item in the **Workspace** panel or by clicking the eye icon in the **Workspace Toolbar.** When lightbulb is black, channel/group is hidden. In the example below, only the red and blue channels of Group 1 are displayed in the **Render View**.


![WorkspacePanel](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Workspace%20window.png?raw=true)

**Note:** You can reorder the channels by dragging and dropping to the desired position. This will affect how the image will be rendered in Layered mode.

Remove a channel from a group by selecting it in the Workspace panel and dragging it to a different group or to the bottom of the panel. This allows you to apply different viewing parameters to different groups of channels. See [Choosing How Channels Are Combined in the Render View Panel](#Choosing-How-Channels-Are-Combined-in-the-Render-View-Panel)

### Workspace Toolbar Tools

The toolbar at the top of the **Workspace** panel partially duplicates tools found in the **Paint Brush** tab of the **Analyze** window (opened from the Main Tool Bar). This allows quick selection (segmentation) of objects of interest in the 3D image.

![Workspace toolbar](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Workspace_Tools.png?raw=true)

Click an icon to do the following (from left to right):

**eye**: View or hide the selected object

**disk**: Save original volume data

**biscuits**: "Bake" (save) modified volume based on 3D visualization parameters 
in **Properties** panel

**X**: Remove selected data from workspace

**Paintbrush+**: Lets you select 3D object across the entire Z plane, within limits set in Clipping Planes panel. Brush properties and selection settings can be adjusted in the Analyze window

**Paintbrush(dot)**: Lets you expand the selection to include connected regions

**Paintbrush–**: Lets you unselect the selected objects

**Broom**: Resets all selections

**Eraser**: Deletes the selected object from the channel

**Saw**: Moves the selected object to a new channel


### Workspace Pop-Up Menus

Right click on any group or channel to reveal a pop-up menu:

![Group and Channel Pop-up menu](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/3a3c3eac3e1bf5ef4d3f8259bd352ac52262c4c0/WorkspaceRightMouseClick.png)

For a group, you can:

**Toggle the Visibility** of the group in the Render View window

**Rename** the group

**Collapse** or **Expand** the group to hide or reveal individual channels in the Workspace panel

**Randomize the Colors** used for each channel in the Render View window

**Add Volume Group**, that is create a new group in the Workspace panel

**Delete** the group from this project


For a channel you can:

**Toggle the Visibility** of the channel in the Render View window

**Rename** the channel

**Duplicate** the channel in the Workspace panel

**Save** the channel volume

After selecting a 3D object with the paintbrushes in the toolbar or the Analyze window. you can use the pop-up menu to: 

**Save 3D Painted Region** as a tif stack or .nrrd file

**Show Entire Volume**, **Show Only Inside of Mask**, or **Show Only Outside of Mask**

**Export Mask**

**Import Mask**

**Bake**, that is, save the modified volume based on 3D visualization parameters 
in **Properties** panel

**Isolate**

**Show All**

**Flip Horizontally**

**Flip Vertically**

In addition you can:

**Randomize the Colors** used for each channel in the Render View window

**Add Volume Group**, that is create a new group in the Workspace panel

**Delete** the channel from this project

and open **Analyze**,  **Information**, **Components & Tracking**, **Noise Reduction**, **Counting and Volume**, **Colocalization Analysis**, and **Convert** windows


## Adjusting 2D Image Brightness and Contrast

2D brightness and contrast adjustments are made in the **Output Adjustment** panel. Making adjustments in this panel allows you to amplify dim signals with minimal amplification of background noise. 

The parameters can be set independently for each color (RGB). If the **Link** checkbox is selected, each parameter is set to the same value for all colors/ 

The 2D parameter values for each color are shared within all channels in a group. Therefore, if channels use composite colors (e.g., purple channel has blue and red components), the same parameters will be used for that color in multiple channels (e.g., red gamma settings will be the same for purple and orange channels). If you want to use different 2D parameters for the two channels, create a new group in the **Workspace** panel by dragging and dropping one channel outside the group. Then, in this example, the red settings for the purple channel can be set differently than red settings for orange channel.

![small GUI 2](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Slide2_small_GUI.jpeg)

Select **Easy Mode** to adjust brightness and contrast at once. If you need more flexibility, deselect Easy Mode. This allows you to adjust gamma, luminosity, and equalization.

<img src="https://github.com/JaneliaSciComp/VVDViewer/blob/images/VVD%20manual_2.jpg" height=485 width=343 alt="" align="top">

**Gamma(Gam):** uses a Gamma curve to adjust color intensity (brightness). This allows you to increase the visibility of dimmer signals without oversaturating brighter signals.

**Luminosity (Lum):** uses a multiplier to adjust color intensity, thus increasing the brightness of all signals.

**Equalization (Eql):** also makes dimmer signals  brighter, but it is less useful than Gam/Lum in most cases. It is most useful for equalizing brightness across time points in 4D data sets.

## Adjusting 3D Channel Properties

After selecting a channel in the **Workspace** panel, you can adjust brightness, contrast, threshold, color, and other channel properties in the Properties panel. If no information appears for the selected channel, make sure the channel isn't hidden (that is, that the lightbulb is not blacked out).

### Parameters on Left Side of Properties panel:

**Note:** Adjusting these properties will affect 3D segmentation results.

![Left side of Properties window](https://github.com/JaneliaSciComp/VVDViewer/blob/images/PropertiesPanelLeft.png?raw=true)

**Gamma**: Brightens dimmer signals without saturating already bright signals

**Saturation Point**: Sets all intensity values greater than the
set value the highest intensity.

**Luminance**: adjusts the brightness of all signals

**Alpha**: adjusts transparency. This is useful for reducing background fluorescence. It needs to be unchecked during 2D slice rendering. 

**Shading**: enhances 3D appearance by adding a shading effect

**Color** allows you to change the color of the channel. There are three ways to do this: 
• Enter values (0-255) for R, G, B (e.g., "255, 0, 0" for red)
• Select all three numbers and replace with "w" for white, "p" for purple, "r" for red, "g" for green, or "b" for blue
• Double-click on the color bar to open the color picker window

**X**, **Y**, and **Z** text boxes: These numbers indicate the voxel size in microns. These numbers are used to determine the scale bar length.

**SclBar**: Check this box to add a scale bar to the image. Indicate the desired length in the text box to the right. Check "Text" to have the length of the scale indicated on the image. Type the number of units long you want the scale bar to be in the text box, then select units from the unit drop-down list. Scale bar options continue on the right side of the Properties panel (see image below). Select the number of decimal places using the **"Digit"** drop-down list. If you check **"Fix Length"**, the length of the bar in the Render View window will remain the same as you zoom in and out, so the number of units it represents will change. With the box unchecked, the number of units represented will remain the same as you zoom, so the length of the bar on the screen will change.

### Parameters on Right Side of Properties panel:

![Right side of Properties panel](https://github.com/JaneliaSciComp/VVDViewer/blob/images/PropertiesPanelRight.png?raw=true)

**Extract Boundary**: This function is good for adjusting the brightness of  background tissue so it doesn't obscure internal signals (e.g., labeled cells)  

**Threshold**: Left slider clips signals below the set value, e.g. to  hide background fluorescence. Right slider clips signals above the set value.

**Shadow / Light**: When the box is checked, this slider enhances the 3D effect

**Sample Rate**: Too high will lead to slower rendering speed, too low generates moire pattern. 0.27 is usually a good balance.

**Colormap**: When the box is checked signal intensity is indicated with color heat map. Sliders allow you to adjust the color range.

**Mask**: If you have selected an object with the [paintbrush tool](#Workspace-Toolbar-Tools). you can hide the unselected portion of the image by checking **"Hide Outside"** checkbox or hide the selected portion by checking the **"Hide Inside"** checkbox.

**Group**: Check boxes to synchronize parameters across all channels in a Group defined in the Workspace Panel. **"Sync"** synchronizes parameters in the Properties panel; **"Sync Spacings"** synchronizes voxel size; **"Depth"** shows Depth mode rendering within a group. This function is good to combine with [Layered mode rendering](#Choosing-How-Channels-Are-Combined-in-the-Render-View-Panel). Set background channel as lower layer, then multi-channels signals are upper layer in different group with this Depth rendering.

### Checkboxes on the far right of the Properties Panel:

**:Inv:** Inverts rendering of signals intensity

**:Index:** Shows a multi-color image that is based on different signal intensity

**MIP:** Shows maximum intensity projection

**Smoothing:** Applies a saddle smoothing filter. This filter is good for deleting voxel lattice pattern from the 0 degree rendering 



## Choosing How Channels Are Combined in the Render View Panel

Use the radio buttons at the top of the **Render View** panel to determine how channels are displayed. You can choose different modes for different groups of channels. For example, a group of 2 channels can be rendered in Composite mode, then layered on top of a second group.

![Left side of Render View toolbar](https://github.com/JaneliaSciComp/VVDViewer/blob/images/RenderViewLeft_left.png?raw=true)

* **Layered:** Channels are rendered individually and layered on top of each other. Determine the layering order by dragging and dropping channels in the **Workspace** panel. All portions of the top channel will be visible, even if they are deeper in the stack than portions of lower channels.
* **Depth:** All channels are rendered at once according to depth in the stack, so more superficial objects obscure deeper objects. Depth relationships are preserved.
* **Composite:** Channels are rendered individually and then blended, so deeper features can be seen.

## Making Deeper Signals Darker

The Depth Attenuation Slider to the left of the Render View window lets you make deeper signals darker. Click the checkbox above the slider to turn depth attenuation on and off. Use the slider to adjust the amount of depth attenuation.

![Example of Depth Attenuation](https://github.com/JaneliaSciComp/VVDViewer/blob/images/DepthAttenuationExample.jpg?raw=true)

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
* dragging or clicking a position on the X, Y, and Z sliders at the bottom of the Render View window
* typing numbers into the X, Y, and Z boxes at the bottom of the Render View window

![Rotation sliders](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Rotation.png?raw=true)


To rotate the image in 45-degree increments, select the "45 increments" checkbox to the right of the rotation sliders.

To return to the original position, click "Reset to 0" to the left of the rotation sliders.

To see the center of rotation on the rendered image, click the "Center" checkbox at the top of the Render View panel. This is helpful when creating movies, but it should be unchecked if you don't want it to appear on a captured image or movie.

![Center checkbox indicated on Render View panel](https://raw.githubusercontent.com/JaneliaSciComp/VVDViewer/c643ccd99805f0042463f7b894567dea2b9963d0/RotationCenterCheckbox.png)



## Repositioning image in Render View panel

To drag the image in the Render View window, hold down the Command key and left mouse button while dragging cursor on the window.

## Changing Image Quality and Smoothing

Image quality can be altered using the Quality drop-down list in the Render View Settings panel.

To smooth the image, check the Intrp box in the Render View Settings panel. With the box checked, trilinear interpolation is used to smooth the image; with it unchecked, you actual voxel values are used.


## Changing 3D Projection Mode

The slider marked "V. AOV." lets you change the 3D graphical projection mode. With the slider all the way to the left ("Ortho" for orthographic), everything is the same size, regardless of depth. It is good for scientific visualization with a scale bar. 

Sliding the slider to 30 or 45 degrees creates a cabinet projection in which closer objects are larger than farther away objects. It is good for sensing object depth in movies. 

![3D Projection Mode Setting](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Render_View_Settings_VAOV.png?raw=true)

## Fly-Through Mode

When the FreeFly checkbox is checked, the image appears as if the camera is inside your sample. The user can check the 3D object from inside.

![FreeFly Checkbox](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Render_View_Settings_FreeFly.png?raw=true)

## Changing Background Color

The background color of the Render View window can be changed by clicking on the color bar next to "Background" in the Render View Settings toolbar. You can choose grayscale or color backgrounds.

![Changing the background color](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Render_View_background.png?raw=true)

## Adding a Legend

To add a legend to the Render View image, click "Legend" in the Render View Settings toolbar. This opens a window that allows you to choose which channels you want to indicate in the legend. Click the left circle at the top of the Legend window to close it. The legend will appear on exported images.

![Adding a Legend to Image](https://github.com/JaneliaSciComp/VVDViewer/blob/images/RenderViewLegend.png?raw=true) 

# Exporting Render View Image

To save the current Render View image as a .tif file, click "Capture" on the Render View Settings toolbar.

![Capture image button](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Render_View_Capture.png?raw=true)

# Clipping Planes

Clipping planes allow you to visualize small sections of your rendered volume at a time. For example, it lets you see individual slices of a z-stack. Clipping panes can be useful when volume property settings are inadequate to reveal occluded structures in thick stacks. For each volume channel, a group of six clipping planes can be adjusted independently. 

![Clipping volume data](https://github.com/JaneliaSciComp/VVDViewer/blob/images/Clipping.png?raw=true) 

## Controls in the Clipping Planes panel

The following controls are present in the Clipping Planes panel, from top to bottom:

![Clipping Panel](https://github.com/JaneliaSciComp/VVDViewer/blob/images/ClippingPanel.png?raw=true) 

**Sync All Chan.**: When this box is checked, all channels use the same clipping plane settings. 
 
**Display Mode**: This drop-down list allows you to change how the clipping panes appear on the rendered volume in the **Render View** window. 
• Normal: Color-coded planes with high opacity.  
• Frame: Only the frame of the planes are shown.  
• LowTrans: Planes are shown with low opacity, not color-coded.  
• LowTransBack: Only the back planes are shown with low opacity.  
• NormalBack: Only the back planes are shown, color-coded as in normal mode.  

**X, Y, and Z sliders**: These sliders set the positions of clipping planes (+X, -X, +Y, -Y, +Z, and -Z. These planes are  color-coded  red, magenta, green, yellow, blue, and cyan. You can also set the locations of the planes by typing numbers into the boxes above and below the sliders. For X and Y, the numbers are in voxels; for Z, the numbers refer to slice numbers. **Note**, when clipping planes are reset, the numbers in the boxes below the sliders show the total number of voxels in the X and Y dimensions and the number of slices in the Z stack.  

**Example:** If the Z+ slider is set to 10 and the Z- slider is set to 20, only slices 10-20 of the image stack will be shown. Set the difference to 1 to visualize a single image from the stack.
  
**Link**: When this box is checked, moving the sliders moves the two opposite clipping planes at the same time. This allows you to quickly scan through all sections in the volume, e.g., to quickly see an entire stack, one slice at a time.

**Reset Clips**: Click this button to remove all clipping planes

**XZ, YZ, and XY buttons**: These buttons and the number boxes below them provide a quick way to set the distance between opposite clipping planes. First type a number into the number box, then click the **XZ**, **YZ**, or **XY** button above that box. **Note:** When you click the **XZ**, **YZ**, or **XY** button, the **Link** box will automatically be checked. You can then use the sliders to change the position of the section.

**Example**: If you type "1" in the box below **XY**, then click **XY**, a single slice from the middle of your volume stack will be displayed in the **Render View** window. The **Link** box is checked, so if you move the Z sliders, you can quickly scroll through the image stack.

### Clipping Plane Rotations
Rotating the clipping planes is useful when a scan is tilted at an angle.  
The group of six clipping planes can be rotated independently of the selected volume channel. 
There are two methods for clipping plane rotations. To directly adjust clipping plane rotations, change the rotation values using sliders or numeric boxes. To rotate clipping planes using rotation controls in the **Render View** panel, first rotate the view to an angle, so that the user is looking straight at a desired XY plane. Then, click “**Align to View**” to rotate clipping planes to align with the intended XY plane. 
**Fix**: When this box is checked, the clipping planes remain in the same place in the **Render View** panel. Then you can see different cross sections of the rendered volume by rotating or translating the object in the **Render View** panel.  
**Display Planes**: When this box is checked, the clipping planes are always visible in the **Render View** window. If it is unchecked, the clipping planes of the selected volume channel are only visible when the mouse cursor is hovered over the **Clipping Planes** panel.
  
# Recording and Exporting Movies 
The **Record/Export** panel enables you to animate certain aspects of a volume within the rendering view and export the movie as a .mov file to use in presentations, etc..
 
## Basic Movies
  
The operations available under the **Basic** tab of the **Record/Export** panel include rotation around the X, Y, or Z axis, time frame progression (from a set of volumes organized as the same tissue over time), and alternation between a set of differing volumes.

![Export/Record Basic](https://github.com/JaneliaSciComp/VVDViewer/blob/images/MoviePanelBasic.png?raw=true)

### Rotation Movies

If you check the **Rotation** box, you will construct a movie in which the volume in the **Render View** window is rotated around the X, Y, or Z axis. The default is Y.  The number in the “Degrees” text box is the total number of degrees the volume will be rotated during the movie. The number of degrees of rotation from one frame to the next depends on what you type in the **Movie Length** and **FPS** (frames per second) boxes. 

Two options are available for rotation speed control.  
• Linear. The rotation speed is constant from the beginning to the end of a movie.  
• Smooth. The rotation accelerates and then decelerates through the movie.

If the **Rewind** box is checked, the movie will rotate the volume back and forth between the starting and end rotation angle. For example, if the number in the "Degrees" box is 45, the movie will show rotation as follows: 0 → 45 → 0  → -45 → 0 degrees.

To view your movie, simply click the green triangular play button at the bottom of the panel. If the "**repeat**" box is checked, the movie will keep playing until you press the stop button 

Click the disk image with **Save...** to export your movie.
  
### Time Sequence and Batch Movies

A **Time Sequence** movie can only be made if you loaded a set of volumes froma a directory that meet the time sequence convention. If you have a directory of 100 files, each labelled “image_T000.tif” through “image_T099.tif”, for example, you have a valid time sequence if your first volume to load is any 1 of the 100 files. VVDViewer will automatically check “Time Sequence / Batch” for you, set the start, end, and current times (based on the # of the file you loaded), and update the movie time slider to where this file is in the sequence.   

A **Batch Sequence** movie plays a sequence of volumes stored in a single directory. For example, if you have “volumeA.tif”, “volumeB.tif”, and “volumeC.tif”, in a directory, and you load “volumeA.tif”, the movie playback will alternate between the three files.The volumes may or may not be related. The playback works exactly the same as with a time sequence. The number of frames equals up to the number of files in the directory in which your first loaded volume is located. 

**Movie Length** is the length (in seconds) the exported movie will be.

**Rewind** When this box is checked, the movie will play forward then backwards

**FPS** (frames per second) determines how long each frame will be shown before advancing to the next frame

To view your movie, simply click the green triangular play button at the bottom of the panel. If the "**repeat**" box is checked, the movie will keep playing until you press the stop button 

Click the disk image with **Save...** to export your movie.

## Advanced Key Frame Movies  

The **Advanced** tab of the **Record/Export** panel allows you to create movies in which the rendered 3D image transitions smoothly through a series of "key frames" that you define. 

To create a Key Frame movie, first change how the volume appears in the **Render View** panel by adjusting one of the following: 

• X, Y, and/or Z Rotation  
• Translation (position in **Render View** window)
• Scale (zoom)  
• Cropping (using the [Clipping Planes](#Clipping-Planes) panel)  
• Visibility (showing or hiding channels via **Workspace** panel) 
• Channel intermixing mode [Layered, Depth, or Composite](#Choosing-How-Channels-Are-Combined-in-the-Render-View-Panel) 

Then, add the frame to the **Key Frames** table in **Advanced** tab of the **Record/Export** panel by clicking the **Add** button below the table.

Repeat as many times as desired. Then when you press the green triangular **Play** button, VVDViewer  interpolate frames between the key frames during playback. Unfortunately, time and batch sequences are not available in combination with key frames.

![Advanced Movie panel](https://github.com/JaneliaSciComp/VVDViewer/blob/images/MoviePanelAdvanced.png?raw=true)

The following information is included in the Key Frames table : 
**ID**: This is the ID number of the key frame. If you choose to, you may reorder key frames by dragging and dropping them anywhere in the list. The ID is generated starting at 1 and increases during the runtime of VVDViewer. The ID is usually the only way to decipher between the various key frames created, unless you add a “Description” (see below).  
**Frame**: This indicates at which movie frame this particular key is active. You may reset the currently viewed key by double clicking on that key.  
**Inbetweens**: This column indicates how many frames will be inserted between this key and the previous key. The first key in the list is always zero.  
**Interpolation**: This can be either “Linear”, which means between the keys, frames are exactly 1/#inbetweens steps from one key to the next, or “Smooth”, which means the frames slowly ramp up to the transition, and slowly ramp down to the end of the key frame in an “S-curve” fashion. This can be changed by clicking on the “Linear” or “Smooth”, which opens a drop-down menu.  
**Description**: You can click and add your own description for each frame to help you determine which key it is.  

Options below the table include:  
**Default**: This sets the default values that will be chosen for **Inbetweens** and **Interpolation** when new keys are added.
**Add**: Adds a new key frame to the list with the current rendering transformations, cropping, and channel visibility as seen in the **Render View** panel.  
**Delete**: Deletes the selected key frame.  
**Del. All**: Deletes all of the key frames in the list.  

**FPS** (frames per second) determines how long each frame will be shown before advancing to the next frame. Note that because you enter the number of frames between each key frame, there is no option to select movie length. Only a FPS is necessary. You can determine the movie time by dividing the total number of frames in the table by the current FPS. For example, if you have 90 frames, and your FPS is 30, the movie will be 3 seconds long.  

## Automatic Key Generation  
The **Auto Key** tab allows you to select an automatic key generation scheme from a list, and then generate key frame animations. You first choose an auto key type, then click “Generate”. Or, you can double-click an option. This brings you to the “Advanced” panel, which contains automatically generated keys. You can then interact with the automatically generated keys using the same controls provided in the “Advanced” panel. Currently, we provide three options for automatic key generation. 
These three options are:  
**Channel Combination nC1**. It sets a key for each isolated channel within a multi-channel data set. You can browse each channel individually with this setting.  
**Channel Combination nC2**. It sets a key for each two-channel pair within a multi-channel data set. You can use this function to visualize colocalization regions between any two-channel combinations.  
**Channel Combination nC3**. Similar to nC2, it sets a key for each triple-channel combination. You can use this setting to visualize all colocalization cases of three channels.  

## Frame Cropping
Often, the important data do not cover the entire render view panel. Recording the whole frame, including a lot of empty space, will make a movie file larger than necessary. The **Cropping** tab allows you to crop what is captured in the rendering frame to a smaller area.  

When "Enable cropping" is selected, a yellow rectangle appears in the **Render View** panel indicating the pixels that will be used in the movie file. The yellow rectangle is set automatically, based on the area that is covered by data. 

The “Center X” and “Y” fields allow you to modify where the center of the movie will be in pixel coordinates. In addition, you can modify the “Width” and “Height”. The yellow box will not be in the output, but will remain visible if “Enable Cropping” is selected. 
The “Reset” button allows you to recalculate the cropping region if you have rotated, zoomed, or panned the view. The cropping square does not resize with the program interface window as you resize it on your computer, but you can click “Reset” to get the snug cropping region back in the render view. 