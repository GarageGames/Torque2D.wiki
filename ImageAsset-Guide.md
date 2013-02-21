# Introduction

All assets are known engine types that allow instances to be created at runtime.  The "ImageAsset", like all assets, is derived from a base type of "[AssetBase](AssetBase-Guide)".  That means it includes all the fields from that type as well as adding its own fields specific to itself.

# TorqueScript Bindings

[ImageAsset](https://github.com/GarageGames/Torque2D/blob/master/engine/source/2d/assets/ImageAsset_ScriptBinding.h)
[AssetBase](https://github.com/GarageGames/Torque2D/blob/master/engine/source/assets/assetBase_ScriptBinding.h)

# Exposed Fields

The ImageAsset type exposes the following fields in addition to those it inherits:

* ImageFile
* CellOffsetX
* CellOffsetY
* CellStrideX
* CellStrideY
* CellCountX
* CellCountY
* CellWidth
* CellHeight
* CellRowOrder
* FilterMode
* ExplicitMode
* Force16bit

In the list above, only "ImageFile" is mandatory, all others are completely optional.

Here's an example of the most basic form of an ImageAsset where only the mandatory "ImageFile" field is specified:

```xml
<ImageAsset
    AssetName="NinjaImages"
    ImageFile="Ninjas.png"	
/>
```
This would produce an asset known as "NinjaImages" and produce a single texture from the image "Ninjas.png" which it expects to be located alongside where the XML ImageAsset file is.

The following is a complete description of each of these fields.

### ImageFile (string)

### CellOffsetX (integer)

### CellOffsetY (integer)

### CellStrideX (integer)

### CellStrideY (integer)

### CellCountX (integer)

### CellCountY (integer)

### CellWidth (integer)

### CellHeight (integer)

### CellRowOrder (bool)

### FilterMode (enum)

### ExplicitMode (bool)

### Force16bit (bool)
