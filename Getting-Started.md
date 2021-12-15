This tutorial explains how to:
- create a dataset from one or several templates located on a github account
- configure the dataset
- process images

# Install BACMMAN

Refer to [this page](https://github.com/jeanollion/bacmman/wiki/Installation) to install BACMMAN

Set the working directory where all data will be stored: right-click on working directory.
[](https://www.github.com/sabilab-arche/tango/wiki/resources/workingDir.png).

# Create and configure a Dataset

## Import template from Github
From the menu: *Dataset* > *Create dataset from github*:
[](https://www.github.com/sabilab-arche/tango/wiki/resources/newDSGithub.png).

This will open a configuration library stored on github.
You can store and retrieve configuration or parts of configuration.
See [this page](https://github.com/jeanollion/bacmman/wiki/Edit-and-manage-configuration-with-Github) for more information.

Enter *sabilab-arche* as username, select the following Configuration template and click OK.
[](https://www.github.com/sabilab-arche/tango/wiki/resources/selectConfig.png).
Enter a name for the dataset. A folder will be created in the working directory. You can also enter a relative path, which allows to organize several dataset withing the working directory.
[](https://www.github.com/sabilab-arche/tango/wiki/resources/newDSName.png).

## Edit the template
This template defines the format of input images (in this case one file containing several channels) as well as the number of detection channels (in this case 4). The number of detection channel must match the number of channels in the input images as well as their order.
You can edit the detection channels in the configuration tab.
In this tab, all parameters are organized in a tree-like structure. Unfold a parameter to display its sub-parameters. Right click on a parameter to edit it.
For instance, to change the name of a detection channel:
[](https://www.github.com/sabilab-arche/tango/wiki/resources/renameDetectionChannel.png).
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
<img align="center" src="https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliCreate.png" height="200"/>
<img align="center" src="https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliRename.png" height="200"/>
</p>
Set the associated detection channel and the parent object class (in this case the Nuclei object class)
<p>
<img align="center" src="https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliSetDetectionChannel.png" height="200"/>
<img align="center" src="https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliSetParent.png" height="200"/>
</p>

We will import the processing pipeline from the configuration library. Open the configuration library:
[](https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliImportConfigGithub.png).

From the configuration library, it is possible to import whole configuration template, but also only parts of it, either pre-processing or processing pipelines (in this tutorial we do not use pre-processing).
- In the *Step* panel select *Processing*
- Select the remote configuration you want to import (in this case nucleoli)
- Select the local object class you want to import the processing pipleline to
- Click on *Copy to local*
<p>
<img align="center" src="https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliConfigLibSet.png" height="200"/>
<img align="center" src="https://www.github.com/sabilab-arche/tango/wiki/resources/nucleoliConfigLibCopy.png" height="200"/>
</p>

When closing the window you will be asked to save the configuration -> select yes.

# Import Images and Run Processing

[](https://www.github.com/sabilab-arche/tango/wiki/resources/importImages.png).
[](https://www.github.com/sabilab-arche/tango/wiki/resources/openInputImg.png).
[](https://www.github.com/sabilab-arche/tango/wiki/resources/runTasks.png).
