Tutorial on Forebrain dataset

# Get Started from scATAC-seq data matrix
## 1. Run SCALE on command line  
```
  SCALE.py -d Forebrain -k 8
```
output:
1. feature.txt
2. cluster_assignments.txt
3. impute_data.txt
4. model.pt
5. tsne.txt

## 2. Results

### visualization
![t-SNE visualization](https://github.com/jsxlei/SCALE/blob/master/docs/png/Forebrain.png)

### clustering results 
![](https://github.com/jsxlei/SCALE/blob/master/docs/png/confusion_matrix.png)
## 2. Downstream analysis
