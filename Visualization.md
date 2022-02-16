# Visualization

## Source and Pre-Processed Images

### Hyperstack

Source and pre-processed images can be visualized by right-clicking on the position :
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/openInputImg.png" height="500"/>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/hyperstack.png" height="500"/>
</p>

If _Open Input Images_ is selected, the source images will be displayed as a virtual hyperstack.
- _Virtual_ means that displayed planes are loaded when needed.
- _Hyperstack_ means that planes are displayed as a multi-dimensional stack (Z, Time, Channels)
- Channels are displayed in the order defined in the configuration

If _Open Pre-Processed Images_ is selected, the pre-processed images will be displayed, the same way as source images.
- If there are pre-processing transformations defined for the selected position and that pre-processing has not beed performed, the command will be disabled.
- If there are no pre-processing transformations defined for the selected position, source images will be displayed.

### Image 5D (Color overlay)

Instead of displaying images as a classical hyperstack, they can be displayed using the Image5D plugin.
This allows to display a _composite_ image in which each channel is associated to a color
To do so:
- Define the color for each channels in the _Configuration_ tab, parameter: _Detection Channel_ > _&lt;Channel&gt;_ > _Color_
- Choose the menu command _Misc > Default Hyperstack Type > Image5D_
- Open images the same way as normal hyperstacks

<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/setChannelColor.png" height="300"/>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/image5d.png" height="500"/>
</p>

Note that Image 5D stacks are not virtual thus take more time to load.

## Interactive Images

- Interactive images are images on which segmented objects and tracks can be displayed as ROI (region-of-interest) in an interactive way.
- It is highly recommended to use shortcuts.
  - Note that in this document, shortcuts are given for the AZERTY preset.
  - Preset can be selected in the menu _Help > Shortcut Preset_.
  - A shortcut table can be displayed from the menu command _Help > Display Shortcut Table_.

### Open Hyperstacks

In the _Segmentation & Tracking Results_ panel of the _Data Browsing_ tab:
Right-click on a position and choose _Open Hyperstack_ and select the object class.

This will display an image in which the channel associated to each object class is displayed. By default, the selected object class is displayed.

Note that:
- If the _Image 5D_ mode is activated, interactive hyperstacks are displayed with the Image5D plugin.
- You can also display hyperstack of subsets of the image: unfold a position and right-click on a item (e.g. a Nucleus) and choose  _Open Hyperstack_ : this will display the same hyperstack within the bounds of the selected object.

### Open Kymographs

In BACMMAN Kymographs are images in which frames are displayed next to each other.
This is the natural way of displaying mother machine data (which can be seen as _1D_ data).
To display kymograph, choose the command _Open Kymograph_ instead of _Open Hyperstack_

<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/kymograph.png" width="800"/>
</p>

### Display Objects and tracks

#### Display Interactive object class

- To display all objects, select the interactive image you which to display objects on and use the shortcut _crtl + A_.
- To display one or a subset of objects, select the rectangle (or freehand line) tool and click on the objects.
- To display all tracks, select the interactive image you which to display objects on and use the shortcut _crtl + Q_.
- To display a subset of tracks: press _S_ to switch to _track mode_, select the rectangle (or freehand line) tool and click on the objects.
- If one object is selected, its attributes (index, parent, next linked object etc...) and associated measurements are displayed on right-click.

<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/interactiveH.gif" height="600"/>
</p>

#### Display Selections

Selections are subsets of an object class in a given dataset. See [this page](https://github.com/jeanollion/bacmman/wiki/Selections) for more details on selections.

To display a selection on an interactive images, right click on the selection and choose _Display Objects_
The displayed selection will not be interactive itself (they will not disappear when clicking on the image for instance).

<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/interactiveH_Sel.gif" height="600"/>
</p>
