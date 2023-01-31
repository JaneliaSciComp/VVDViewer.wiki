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
