# Introduction
The GUI system in T2D allows you build dialogs with controls to handle things like menus and in-game option screens. The system has been handed down from T3D and remains very similar to its roots. However, there are a few differences to using the GUI system in T2D. Most notably, it's easy to build your own user interfaces out of sprites. Doing so has some advantages, but a basic knowledge of the GUI system is still necessary to setting up a SceneWindow.  Because this topic is so expansive, we will start with an overview of how the GUI system works and them move on to the details of each control and how it can be used.

_Please note: This guide is a work in progress. The GUI system is large and documenting it will take us some time. Please be patient. Also, the changes listed here apply to the latest version of the engine, currently in the development branch._

# Overview

All GUI controls inherit from a single object aptly called GuiControl. GuiControl inherits from SimGroup which means that it can hold other controls inside of it. Each control has a set of its own properties, such as position and extent, and a set of shared properties which are contained in a different object called a GuiControlProfile. Every control needs to have a profile. The profile contains values such as the fill color. So the obvious question is, why do it this way? There are several advantages. First, you could change the entire look of a control simply by giving it a different profile.  You could also change a value of a profile and immediately affect every control that uses it. So if all your buttons share a single button profile, you can change the button profile in one place and every button will change. This idea has been used with great success in other programming fields like web development where HTML and CSS fill the same roles as controls and profiles.

Unfortunately, there is also a downside to doing it this way. Namely, the GuiControlProfile has a lot of fields and each control can pick and choose which values it will actually use. How will you know which fields of the profile will be used with each control? By reading this documentation of course!

## Putting Your GUIs on the Screen
Before we go an further, we need to cover some basics. Let's walk through the steps needed to get your GUIs up on the screen.

1. Call createCanvas() to create an instance of GuiCanvas and wire it up to a window. The canvas will be a named object called "Canvas" and you can only have one. The canvas is actually a GuiControl as well and you can learn more about it in the List of Controls below. For now, let's just say the canvas is top level GUI element. If you want anything to appear before the user, you need to hand it to the canvas.

    createCanvas("Window Name");

2. Call Canvas.setContent() to set a GuiControl as the current "screen" that appears before the user.

    Canvas.setContent(%myScreen);

In this example, %myScreen would hold a GuiControl and that control would probably have several children, including a SceneWindow. More on that later.

3. When you want another GUI to go over the main screen, you push a "dialog" onto the Canvas.

    Canvas.pushDialog(%myDialog);

Here %myDialog also contains a GuiControl. This dialog could actually cover the whole screen, but then you might as well use setContent() instead. So it makes sense if you use this for the control to cover part of the screen. This has been compared to a save or open dialog that you see in most applications. Most importantly, when you push a dialog onto the canvas, the dialog will capture all input events until it is removed with popDialog(). You can stack multiple dialogs in the Canvas.

## Common Properties
These are properties that exist on every control because they inherit them from GuiControl. It's super important to understand these so we'll cover them here before we get to the master list.

### Position
This is the position of the top left corner of the control with (0,0) being the top left corner of its parent control. Larger y positions are further down the screen. This matches the way most screen/window positioning works in most operating systems, but it is backwards from the way a Scene works.

### Extent and MinExtent
This is the width and height of the control. The extent will change automatically when its parent's extent changes based on the values of HorizSizing and VertSizing which are covered next. There's also a callback when the extent changes called onExtentChange(). It is important for SceneWindows to catch this to adjust their camera ratio. More on that in the SceneWindow section below. As you would expect, MinExtent is the smallest that the control can become.

### HorizSizing and VertSizing
Here's where things get confusing. These settings determine how a control is repositioned and resized when its parent is resized. This is based on its related size/position when it is added to its parent. The possible options are center, relative, left/top, right/bottom, and width/height.

1. Center: The control will stay centered in its containing parent. The extent of the object will not change - only the position.
2. Relative: The control will maintain the same position and extent to its parent. So if the parent doubles in size so will the control. Also the distance between the edges will double. Basically this matches zooming in and out on the GUI.
3. Left/Top and Right/Bottom: Any change to the parent's size will be applied to the distance between the control and the specified edge which effectively anchors the control to the opposite edge.
4. Width/Height: These settings allow the only extent of the control to change. So the control will remain the same number of pixels from the edges of its parent. This is kind of like anchoring the control to both edges.

### Profile
This is the GuiControlProfile that the control will use. The profile holds a lot of information on how a control should look and can be quickly swapped to change the entire look of a control. See below for more.

### Visible
Do you really need me to explain this? True means it gets rendered. False means it's hidden.

### TooltipProfile, HoverTime, TooltipWidth, and Tooltip
Every control can have a tool tip. These four fields control how that tip works. The HoverTime determines how long the cursor should "hover" over a control before the tip appears (1000 = 1 second) and the width is used to determine how wide the tip is in pixels. The field Tooltip is the actual text of the tip. The TooltipProfile is another GuiControlProfile that is used to determine the look of the tip. If this is not set it will fall back to the profile for the control. It uses the profile's font, fontSize, fillColor, fontColor, and border settings.

## Less Common Properties
There are some properties that are inherited from the GuiControl but aren't always used. These properties are more specific in their function.

### Text and TextID
The text of a control can appear in different places depending on the control. For example, the button control will place the text on the button. The textID finds the text in the localization system and sets the text. You should only need one of these. Not all controls render their text.

### Command and AltCommand
Both of these properties take a string of code that will be evaluated at certain points. For example, the GuiButtonCtrl calls the command when it is clicked. Most controls don't use both command and altCommand. Generally, the command is code that is called during the use of the control, whereas altCommand is called when the control is done being used. But there are no hard rules here! Just two commands that each control can use as they see fit. See the detailed section below for each control to see which command you should set.

### Accelerator
The Accelerator Key gives you an easy way to set a key that will activate the control. What that means exactly depends on the control. A button control for example will simulate a click. If another control absorbs a key press nothing will happen. This basically give you an easy way to build hot keys into your GUIs.

## GuiControlProfile
This class is not actually a GuiControl. Instead it holds a handful of common values that each control uses to render itself. Here is a list of all of those properties. Most controls won't use all of these properties and you'll want to go the section for the control in question to see exactly which properties should be set for a control.

* **tab** - True if the tab key can be used to access the control.
* **canKeyFocus** - True if the control can be given keyboard focus.
* **mouseOverSelected** - True if a control becomes "selected" when the mouse is over it.
* **modal** - This generally only applies top level controls that are pushed onto the Canvas with pushDialog(). True means that it will allow events that it doesn't consume to pass to the dialog or screen below it in the stack. False means that it will consume all events. Sounds scary...

* **opaque** - This is true if the object is not completely translucent. The fillColor will only be used if opaque is true. This does not affect border rendering.
* **fillColor** - Normally this is used for the background of the control.
* **fillColorHL** - The HL stands for HighLight. This color is typically used when a control is hovered over. There are variations for font colors and borders that match this as well.
* **fillColorSL** - The SL stands for Selected. Use of this color is control specific.
* **fillColorNA** - The NA stands for Not Active. This color is used for disabled controls.

* **borderDefault** - A GuiBorderProfile that is used for all four borders of a control. This can be overridden with more specific settings. See the next section for more details on a GuiBorderProfile.
* **borderLeft, borderRight, borderTop, and borderBottom** - Profiles that can be used to override the borderDefault setting for a specific edge.

* **fontType** - The name of the font that should be used by the control.
* **fontSize** - You guessed it! The size of the font that should be used by the control.
* **fontColor** - The color of the font.
* **fontColorHL, fontColorSL, and fontColorNA** - The variant font colors for HighLight, Selected, and Not Active.
* **fontColorLink and fontColorLinkHL** - As the name suggests, some controls use this to render links and HighLighted links.
* **fontCharset** - Possible values are: ANSI, SYMBOL, SHIFTJIS, HANGEUL, GB2312, CHINESEBIG5, OEM, JOHAB, HEBREW, ARABIC, GREEK, TURKISH, VIETNAMESE, THAI, EASTEUROPE, RUSSIAN, MAC, and BALTIC.
* **justify** - Handles how the font is aligned. Possible values are left, right, or center.
* **textOffset** - The offset of the text from the position that it would normally be rendered.

* **autoSizeWidth and autoSizeHeight** - True if the control should expand to fit its contents.
* **returnTab** - True for certain controls will cause the return key to simulate a tab press instead.
* **numbersOnly** - The control should only allow numbers. Mostly useful with text edit controls.
* **cursorColor** - The color of the blinking text cursor in text edit controls.

* **bitmap** - The name of the bitmap file to use for the control. Typically you would start this string with a carrot (^) followed by the name of the module and then the file path to the image. Many controls break this image into multiple pieces based on a separator color. The separator color can be any color and is determined by the color of the top left pixel in the image. The number of and configuration of the bitmap pieces needed are highly dependent on the control. See the section below for the control you're interested in. If you want the control to render without a bitmap then don't set this entirely. Setting it to an empty string will result in an error.

* **soundButtonDown** - A sound asset that should be played when a button is pressed down. Obviously, not all controls will use this.
* **soundButtonOver** - A sound asset that should be played when the cursor enters a control.

* **profileForChildren** - The profile to use with children controls (such as the scroll bar on a popup menu) when defined.

## GuiBorderProfile
These profiles can be assigned to a GuiControlProfile either as a default border profile that covers all sides, or as a profile that covers a specific side. This allows you to control the look of each side separately from the others. This also has variations for the different control states, allowing you to customize the way each control looks.
* **border** - An integer stating the size of the border. Use zero for no border.
* **borderHL, borderSL, and borderNA** - The variations of the size of the border based on the control's state.
* **borderColor** - The color of the border.
* **borderColorHL, borderColorSL, borderColorNA** - The variations of the borderColor based on the control's state.
* **underfill** - True if the control's fillColor should appear under the border. This really only matters if you decide to use partially transparent colors for your boarder.

# List of Controls
Up to this point, we've covered in a general way how the Gui system works. This section will take an in depth look at each control. These are grouped with similar controls together. The most important controls come first.

## GuiControl
All controls inherit from the GuiControl. In most cases, the only reason to use the GuiControl directly is as a container to hold other controls. The GuiControl renders using the standard fillColor and border settings. Here is an example of a plain GuiControl rendered over the Truck Toy.

![GuiControl Example](https://raw.github.com/wiki/GarageGames/Torque2D/GUI_Images/GuiControl.png)

## GuiCanvas
The GuiCanvas is a very special control that sits at the root of the GuiControl tree. Normally, there is only one canvas - named variable aptly called "Canvas". This is initiated through createCanvas(). The canvas can then set a GuiControl as its content and show additional GuiControls as dialogs. Details of all the functions available to the canvas can be found in the Doxygen documentation. A simple review of the code shows that the canvas does not use a GuiControlProfile at all. Like other controls, it uses position and extent.

## SceneWindow
This is the only GuiControl that doesn't start with "Gui" so you know it's special! As it turns out, the concept of the SceneWindow is extremely important to developing with T2D which is why is already covered in the [Getting Started Guide](https://github.com/GarageGames/Torque2D/wiki/Getting-started-guide#chapter-7-creating-and-using-a-scenewindow). To summarize, the SceneWindow is a GuiControl that renders a Scene to the screen. The various functions of the SceneWindow are covered by the Doxygen documentation.

The SceneWindow uses its profile's font and fontColor to render metrics. The background of the metrics banner uses the fillColor.

The position and extent of the SceneWindow is also important. When the extent of the SceneWindow changes, it will not adjust the camera area covering the scene. If the ratio of width to height for the scene does not match that of the camera then the image will appear stretched. To combat this, you should respond to the onExtentChange() callback and adjust the area of the camera to match the new extent.

    MySceneWindow::onExtentChange(%this, %bounds)

The new bounds for the SceneWindow are passed into this callback. This is a space-separated string that contains positionX, positionY, width, and height.

## GuiButtonCtrl
This is a common push button. There are several ways to handle clicks on the button, all detailed below.

**Settings**
* **text** - The button will render the text over the surface of the button within the borders.
* **command** - The button evaluates the contents of the command string if the button is clicked or otherwise activated. If no command is given, the button instead will call the onAction() callback.

**Callbacks**
* **onTouchEnter()** - Called when the mouse passes over the button.
* **onTouchLeave()** - Called when the mouse leaves the button.
* **onTouchUp()** - Called when the mouse button is released over the control.
* **onClick()** - Called when the button is clicked, either with the mouse or with the accelerator key.
* **onRightClick()** - Called when the right mouse button is released over the control.
* **onAction()** - Called if no command is set after calling onClick().

**Profile Fields Used**
* **FillColor and Border** - If no bitmap is given, the button is rendered in the same way as the GuiControl and uses fillColor and border settings to do that.
* **Tab** - True allows the button to be selected using the tab key.
* **canKeyFocus** - Will receive keyboard inputs first if this is true and the button is interacted with.
* **soundButtonDown and soundButtonOver** - These sounds will be played if useMouseEvents is set to true.
* **justify** - This will determine how the text is aligned within the button.
* **bitmap** - A bitmap can be used to render the display of the control. Note that the control will still use the border size to determine text placement. If the bitmap has text on it, then be sure to leave the text field blank. For the bitmap to work, **there must be a full 36 sections** to the bitmap (9 sections for each of the 4 button states). The button states in order are normal, highlight, selected, and disabled. Here is an example magnified x4.

![GuiButton Bitmap Example](https://raw.github.com/wiki/GarageGames/Torque2D/GUI_Images/buttonBitmapExample.png)

As you can see, each section is divided by a red line. The dividing color is determined by the top left pixel. The corner images will not be stretched. The other images will be stretched to fit the size the button.

## GuiCheckBoxCtrl
The checkbox inherits from GuiButtonCtrl. The information for that control still applies to the checkbox but it won't be repeated here. Checkboxes expand on basic buttons by allowing them to toggle on and off. With the right settings, the GuiCheckBoxCtrl could be made to look and work like a normal button with toggling.

**Settings**
* **stateOn** - Set this to true to start the checkbox as checked.
* **boxOffset** - The offset from the top left corner of the control that the actual checkbox should be rendered. Note that the entire control is still clickable.
* **boxExtent** - The size in width and height of the actual rendered checkbox. Note that the extent of the box cannot go outside the bounds of the control.
* **textOffset** - The offset from the top left corner of the control that the text area will begin.
* **textExtent** - The width and height of the area that the text will be rendered in. Note that the textExtent will not expand outside of the control's extent.

**Callbacks** - Has the same callbacks as GuiButtonCtrl.

**Profile Fields Used** - Uses the same fields as GuiButtonCtrl.
* **bitmap** - A bitmap can be used to render the checkbox. The bitmap will only apply to the boxOffset and boxExtent. The checkbox requires a bitmap with **six frames**. The frames are off, on, off hover, on hover, off disabled, and on disabled. Here is an example magnified x4.

![GuiButton Bitmap Example](https://raw.github.com/wiki/GarageGames/Torque2D/GUI_Images/checkBoxExample.png)

## GuiRadioCtrl
The radio button inherits from GuiCheckBoxCtrl so the information about that control applies to the radio button as well. Radio buttons stay on when clicked, but only one radio button in a group can be on at a time. Default rendering for radio buttons render them as circles instead of squares.

**Settings**
* **groupNum** - Radio buttons of the same group should have the same groupNum. When one button is clicked, the other buttons in the same group turn off (they "radio" to the other buttons that they should turn off).

**Callbacks** - Has the same callbacks as GuiButtonCtrl.

**Profile Fields Used** - Uses the same fields as GuiButtonCtrl.
* **border** - Since radio buttons are rendered as circles, they only have one border. As such, only the borderDefault value is used. The more specific settings, like borderLeft, are ignored.
* **bitmap** - A bitmap can be used to render the radio buttons. The bitmap will only apply to the boxOffset and boxExtent. Like the checkbox, the radio button requires a bitmap with **six frames**. The frames are off, on, off hover, on hover, off disabled, and on disabled. Here is an example magnified x4.

![GuiButton Bitmap Example](https://raw.github.com/wiki/GarageGames/Torque2D/GUI_Images/radioButtonExample.png)

### GuiImageButtonCtrl: Depreciated
Inherits from GuiButtonCtrl. This button control actually uses modern assets instead of bitmaps. However, we hope to roll that functionality into the other buttons and remove this one. For now, it is best not to use it in new code.

## GuiSceneObjectCtrl
## GuiSpriteCtrl
## GuiScrollCtrl
## GuiAutoScrollCtrl
## GuiCtrlArrayCtrl
## GuiDragAndDropCtrl
## GuiDynamicCtrlArrayCtrl
## GuiFormCtrl
## GuiFrameCtrl
## GuiGridCtrl
## GuiPaneCtrl
## GuiRolloutCtrl
## GuiStackCtrl
## GuiTabBookCtrl
## GuiTabPageCtrl
## GuiWindowCtrl
## GuiControlListPopup
## GuiDebugger
## GuiEditCtrl
## GuiFilterCtrl
## GuiGraphCtrl
## GuiImageList
## GuiMenuBar
## GuiSeparatorCtrl
## GuiArrayCtrl
## GuiBackgroundCtrl
## GuiBitmapBorderCtrl
## GuiBitmapCtrl
## GuiFadeinBitmapCtrl
## GuiBubbleTextCtrl
## GuiColorPicker
## GuiConsole
## GuiConsoleEditCtrl
## GuiConsoleTextCtrl
## GuiInputCtrl
## GuiListBoxCtrl
## GuiMessageVectorCtrl
## GuiMLTextCtrl
## GuiMLTextEditCtrl
## GuiMouseEventCtrl
## GuiPopUpCtrl
## GuiPopUpCtrlEx
## GuiProgressCtrl
## GuiScriptNotifyCtrl
## GuiSliderCtrl
## GuiTextCtrl
## GuiTextEditCtrl
## GuiTextEditSliderCtrl
## GuiTextListCtrl
## GuiTickCtrl
## GuiTreeViewCtrl
