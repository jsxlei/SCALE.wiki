## Tutorial on Forebrain dataset

Get Started from scATAC-seq data matrix
## 1. Run SCALE (command line)  
```
  SCALE.py -d Forebrain -k 8
```
all results are saved in default output dir **output/**

## 2. Results (python environment)
Load required packages
```
import pandas as pd
import numpy as np
import sklearn.metric import confusion_matrix
from matplotlib import pyplot as plt
import seaborn as sns

from scale.plot import plot_confusion_matrix, plot_embedding, plot_heatmap
from scale.utils import read_labels, reassign_cluster_with_ref, pairwise_pearson
from scale.specifity import *
```

### visualization
t-SNE embedding is saved in **tsne.txt** and **tsne.pdf** labeled by cluster assignments.
![t-SNE visualization](https://github.com/jsxlei/SCALE/blob/master/docs/png/Forebrain.png)

### clustering results 
clustering results are saved in **cluster_assignments.txt**
```
y = pd.read_csv('output/cluster_assignments.txt', sep='\t', index_col=0, header=None)
```

### imputation
imputed data are saved in **imputed_data.txt**
```
imputed = pd.read_csv('output/imputed_data.txt', sep='\t', index_col=0)
```

### feature
latent feature are saved in feature.txt, we can plot this feature:
```
feature = pd.read_csv('output/feature.txt', sep='\t', index_col=0, header=None)
plot_heatmap(feature.T, y, 
             figsize=(8, 3), cmap='RdBu_r', vmax=8, vmin=-8, center=0,
             ylabel='Feature dimension', yticklabels=np.arange(10)+1, 
             cax_title='Feature value', legend_font=6, ncol=1,
             bbox_to_anchor=(1.1, 1.1), position=(0.92, 0.15, .08, .04))
```

![](https://github.com/jsxlei/SCALE/blob/master/docs/png/feature_heatmap.png')
## 2. Downstream analysis
