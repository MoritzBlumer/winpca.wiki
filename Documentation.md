# Program structure

WinPCA is structured into different methods that can sequentially executed to run windowed PC analyses, process results and to create interactive plots.
Methods are invoked by typing ```winpca {method}```. A manual page for each method is available via ```winpca {method} -h```.

```winpca pca``` and ```winpca pcangsd``` perform the windowed PC analyses on genotype or genotype likelihood data, respectively. 
```winpca polarize``` (attempts to) harmonize the signs of the window's PCs along a chromosome (by default, it is invoked by ```winpca pca``` and ```winpca pcangsd```). ```winpca flip``` can be applied to reflect values for one or both PCs for an entire chromosome, or for specific windows (e.g. if ```winpca polarize``` did not succeed in harmonize all windows). ```winpca chromplot``` takes existing results from a ```winpca```run and (using [plotly](https://plotly.com/python/)) creates interactive plots for PC1 or PC2 which can be optionally annotated with metadata (e.g. sampling location, sequencing depth, ...) for a single chromosome. ```winpca genomeplot``` similarly generates a compound plot for multiple input chomosomes.

