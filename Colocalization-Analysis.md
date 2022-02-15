
## Extract Colocalization Data

In order to analyse 

[Create a Selection](https://github.com/jeanollion/bacmman/wiki/Selections) of the nuclei you want to extract colocalization data from.



## Analysis with R
In order to read hdf5 file, one need to have the [`rhdf5` package](https://www.bioconductor.org/packages/devel/bioc/vignettes/rhdf5/inst/doc/rhdf5.html) installed
```R
install.packages("BiocManager")
BiocManager::install("rhdf5")
```

Open the file in which colocalization data was extracted:

```R
library(rhdf5)
h5f = H5Fopen("/path/to/file.h5")
```

This file contains one dataset per nucleus.
The path of the dataset is `selection-name`/`dataset-name`/`position-name`/`feature-name`/`nucleus-name`, where
- `feature-name` is by default `ColocalizationData`
- nucleus name in the form `frame-idx_f00000`.

To list all nucleus names use the command :

```R
h5f&"selection-name/dataset-name/position-name/feature-name"
```

To get a dataset:
```R
dataset = h5f$"selection-name/dataset-name/position-name/feature-name/nucleus-name"
```

the first axis corresponds to the different locations within the segmented nucleus space and the second one corresponds to the selected channels.
