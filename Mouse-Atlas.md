## Tutorial on Mouse Atlas dataset

SCALE supports for scATAC-seq of large data (100,000 or greater) with scalable time. Usually, these data are stored in sparse data form, like mtx format. Here we introduce how to use SCALE for this format.

There should be three files store together in one folder:  
* **count matrix**: data.mtx or data.mtx.gz  
* **peaks**: peaks.txt  
* **barcodes**: barcodes.txt  

We define a class [SingleCellDataset](https://github.com/jsxlei/SCALE/blob/master/scale/dataset.py) to load scATAC-seq data.

### Get started
Download the **mouse atlas** dataset [[Download]](https://cloud.tsinghua.edu.cn/d/cb184fb60c574cffa93e/)

### Run SCALE (command line)
```
SCALE.py -d mouse_atlas -k 30 -x 4
```
#### Notes
* We remove peaks accessible (value > 0) in less than 4% of total cells. There are ~20,000 peaks left after filtering.   
* We recommend the kept peaks should in the range of 10-30 thousand for the default structure of SCALE.
* If the data quality is very good and the original peaks number is no more than 100,000, you can try to keep them all.
* The imputed data can very large, since the data is filled with float values, we recommend transform the imputed data into binary with option [--binary]
  ```
  SCALE.py -d mouse_atlas -k 30 -x 4 --binary
  ``` 

### visualization and clustering
t-SNE embedding is saved in **tsne.txt** and **tsne.pdf** labeled by cluster assignments in **cluster_assignments.txt**

![](https://github.com/jsxlei/SCALE/wiki/png/mouse_atlas.png)

Select the interesting peaks and change the sparse matrix into dense matrix,  

    from scale.dataset import read_mtx
    import pandas as pd

    data, peaks, cell_id = read_mtx(input_dir)
    data = pd.DataFrame(data.toarray(), index=peaks, columns=cell_id)
    data = data.loc[peak_interest]


then perform downstream analysis similar to [tutorial of Forebrain](https://github.com/jsxlei/SCALE/wiki/Forebrain) 