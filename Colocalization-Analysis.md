_this page is under construction_

# Extract Colocalization Data

In order to visualize colocalization of two signals within the nucleus space, we we will extract the signal values for each nuceli to be inspected.

The first step is to [create a Selection](https://github.com/jeanollion/bacmman/wiki/Selections) of the nuclei you want to extract colocalization data from.

Then we will extract the data into a hdf5 file.
To do so, right click in the `Tasks to execute` panel of the `Dataset` tab and choose `Add new dataset extraction task`

![](resources/extract_coloc1.png)

Set up the extraction task as follow:
- select the previousy created selection
- set the output file
- choose the feature : ColocalizationData and
- set up the channels to be extracted (choose object classes associated to these channels). Note that you can extract more than two channels.
- Set the object class: Nucleus
![](resources/extract_coloc2.png)

Click ok, the corresponding task will appear in the `Tasks to execute` panel.
Right-click and choose `Run All Tasks`

![](resources/extract_coloc3.png)

This will extract the colocalization data in the selected output file.
This file contains one dataset per nucleus.
The path of the dataset is `selection-name`/`dataset-name`/`position-name`/`feature-name`/`nucleus-name`, where
- `feature-name` is by default `ColocalizationData`
- nucleus name in the form `frame-idx_f00000`.

# Analysis in Python

## Dependencies


```python
pip install h5py matplotlib scipy
```

```python
import h5py
import matplotlib.pyplot as plt
import numpy as np
from scipy.stats import gaussian_kde
```

## Open the file and access data

Open the file in which colocalization data was extracted:


```python
coloc_file = h5py.File("/data/Images/MNHN/AG210518/ColocalizationData.h5")
```

This file contains one dataset per nucleus.

The path of the dataset is `selection-name`/`dataset-name`/`position-name`/`feature-name`/`nucleus-name`
- `feature-name` is by default `ColocalizationData`
- nucleus name in the form `frame-idx_f00000`.

To list all nucleus names use the command :
```python  
coloc_file["selection-name/dataset-name/position-name/feature-name"].keys()
```


```python
coloc_file["noyaux/AG210518/AG210518-lame9/ColocalizationData"].keys()
```




    <KeysViewHDF5 ['0-1_f00000', '0-4_f00000', 'labels', 'originalDimensions']>




To get a dataset use the command
```Python
dataset = coloc_file["selection-name/dataset-name/position-name/feature-name/nucleus-name"]
```



```python
dataset = coloc_file["noyaux/AG210518/AG210518-lame9/ColocalizationData/0-1_f00000"][0] # with [0] we remove the first axis that is always of size 1
dataset.shape # this command displays the size in each dimension
```




    (2, 474490)



The shape (size in each dimension) is (2, 474490)
- the 1st dimension the second one corresponds to the selected channels
- the 2nd dimension corresponds to the different locations within the segmented nucleus space (pixels)

To access the 3rd value of the 1st channel:
```python
value = dataset[0, 3]
```

## Display Colocalization graph

### Scatterplot


```python
plt.figure(figsize=(8, 8))
plt.scatter(dataset[0], dataset[1], s=70, alpha=0.1)
plt.title("Scatterplot", fontsize=18, y=1.03)
plt.xlabel("Channel 1", fontsize=14, labelpad=15)
plt.ylabel("Channel 2", fontsize=14, labelpad=15)
plt.tick_params(labelsize=12, pad=6);
```



![png](resources/ColocalizationData/output_14_0.png)



### 2D Histogram


```python
nbins = 100
plt.figure(figsize=(8, 8))
plt.title('2D Histogram')
h2d = plt.hist2d(dataset[0], dataset[1], bins=nbins)
```



![png](resources/ColocalizationData/output_16_0.png)



### Density Plots


```python
nbins = 100
k = gaussian_kde(dataset[0:2])
xi, yi = np.mgrid[dataset[0].min():dataset[0].max():nbins*1j, dataset[1].min():dataset[1].max():nbins*1j]
zi = k(np.vstack([xi.flatten(), yi.flatten()]))
```


```python
plt.figure(figsize=(8, 8))
plt.title('2D Density')
p=plt.pcolormesh(xi, yi, zi.reshape(xi.shape), shading='auto')
```



![png](resources/ColocalizationData/output_19_0.png)




```python
plt.figure(figsize=(8, 8))
plt.title('2D Density with shading')
p=plt.pcolormesh(xi, yi, zi.reshape(xi.shape), shading='auto')
```



![png](resources/ColocalizationData/output_20_0.png)




```python

```
