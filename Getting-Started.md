This tutorial illustrates how to:
- Create a dataset from one or several templates located on a github account
- Configure the dataset
- Process images

# Install BACMMAN

Refer to [this page](https://github.com/jeanollion/bacmman/wiki/Installation) to install BACMMAN.

Set the working directory where all data will be stored: right-click on working directory.
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/workingDir.png" height="500"/>
</p>

# Create and configure a Dataset

## Import template from Github

From the menu: *Dataset* > *Create dataset from github*:
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/newDSGithub.png" height="500"/>
</p>

This will open a configuration library stored on github.
You can store and retrieve configuration or parts of configuration.
See [this page](https://github.com/jeanollion/bacmman/wiki/Edit-and-manage-configuration-with-Github) for more information.

Enter *ARChE-MNHN* as username, select the following Configuration template and click OK.
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/selectConfig.png" height="250"/>
</p>
Enter a name for the dataset. A folder will be created in the working directory. You can also enter a relative path, which allows to organize several dataset withing the working directory.
![](https://www.github.com/ARChE-MNHN/tango/wiki/resources/newDSName.png).

## Edit the template
This template defines the format of input images (in this case one file containing several channels) as well as the number of detection channels (in this case 4). The number of detection channel must match the number of channels in the input images as well as their order.
You can edit the detection channels in the configuration tab.
In this tab, all parameters are organized in a tree-like structure. Unfold a parameter to display its sub-parameters. Right click on a parameter to edit it.
For instance, to change the name of a detection channel:
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/renameDetectionChannel.png" height="500"/>
</p>
You can also remove or add detection channel.

## Object Classes

Object classes represent a type of object to be detected.
Object classes have 3 main features:
- Detection channel: they are associated to a detection channel, and several object classes can be associated to a single detection channel.
- Parent object class: object classes can also have a parent object class, in which they will be stored. This allows to define a custom hierarchical structure.
- Processing pipeline: the parameters that defined how the object class is segmented (and tracked)
In the template a single object class that defined Nuclei has been created. It has no parent object class.

### Nucleoli
We will create a second object class associated to Nucleoli:

Add an object class and rename it:
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliCreate.png" height="500"/>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliRename.png" height="500"/>
</p>
Set the associated detection channel and the parent object class (in this case the Nuclei object class)
<p>0
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliSetDetectionChannel.png" height="500"/>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliSetParent.png" height="500"/>
</p>

We will import the processing pipeline from the configuration library. Open the configuration library:
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliImportConfigGithub.png" height="500"/>
</p>

From the configuration library, it is possible to import whole configuration template, but also only parts of it, either pre-processing or processing pipelines (in this tutorial we do not use pre-processing).
- In the *Step* panel select *Processing*
- Select the remote configuration you want to import (in this case nucleoli)
- Select the local object class you want to import the processing pipleline to
- Click on *Copy to local*
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliConfigLibSet.png" height="500"/>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/nucleoliConfigLibCopy.png" height="500"/>
</p>

When closing the window you will be asked to save the configuration: select _Yes_.

# Import Images and Run Processing

## Import Images

To import images use the menu command _Run > Import/re-link image_
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/importImages.png" height="500"/>
</p>

For each imported position, one element will be displayed in the _Positions_ panel.

Note that BACMMAN support several file organizations (single file, one file per channel or one file per channel and per frame), this can be configured in the _Configuration tab_ under the parameter _Import Method_ (see the hint of this parameter for more details)

BACMMAN can also import images directly from a OMERO server. See [this page](https://github.com/jeanollion/bacmman/wiki/Omero) for more details.

Imported images can be visualized by right-clicking on the position :
<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/openInputImg.png" height="500"/>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/hyperstack.png" height="500"/>
</p>

## Run processing

Image processing is performed in two main steps:
1. Pre-Processing: a set of transformations is applied to raw images and the resulting images is saved locally in the folder Output/<Position>/pre-processed. This is useful for denoising, rotation, cropping etc.. Pre-processing can be adjusted from one position to the other. In a configuration, one defined a template, that is automatically copied to each position, and can then be modified on each position. This step is optional.
2. Processing: segmentation (object detection) and tracking (matching between frames). This step is performed for each object class respecting their order. Segmentation and tracking result is saved in database files Output/&lt;Position&gt;/segmented_objects/objects_&lt;i&gt;.db (for the object class of index _i_)

In this case no pre-processing is set, so there is no need to run pre-processing. If pre-processing is run, source images will be simply copied in the

<p>
<img align="center" src="https://www.github.com/ARChE-MNHN/tango/wiki/resources/runTasks.png" height="500"/>
</p>

See [this page](Visualization) to visualize segmented objects and tracks on interactive images.
