# Program structure

WinPCA is structured into different methods that can sequentially executed to run windowed PC analyses, process results and to create interactive plots.
Methods are invoked by typing ```winpca {method}```. A manual page for each method is available via ```winpca {method} -h```.

```winpca pca``` and ```winpca pcangsd``` perform the windowed PC analyses on genotype or genotype likelihood data, respectively. 
```winpca polarize``` (attempts to) harmonize the signs of the window's PCs along a chromosome (by default, it is invoked by ```winpca pca``` and ```winpca pcangsd```). ```winpca flip``` can be applied to reflect values for one or both PCs for an entire chromosome, or for specific windows (e.g. if ```winpca polarize``` did not succeed in harmonize all windows). ```winpca chromplot``` takes existing results from a ```winpca```run and (using [plotly](https://plotly.com/python/)) creates interactive plots for PC1 or PC2 which can be optionally annotated with metadata (e.g. sampling location, sequencing depth, ...) for a single chromosome. ```winpca genomeplot``` similarly generates a compound plot for multiple input chomosomes.

# ```winpca pca```

<sub><sup>

| Argument | Type | Required | Default | Description |
| -------------------------------------- | --- |  --- | ----| -------------------------------- | 
| ```-n```/```--name```          | str   | yes  | NA | Name of the run, i.e. prefix for all results generated in this WinPCA analysis. |
| ```-v```/```--vcf```           | str   | yes* | NA | Path to (optionally gzipped) VCF file with GT field. |
| ```-t```/```--tsv```           | str   | yes* | NA | Path to (optionally gzipped) TSV file with genotypes (see README for specifications). |
| ```-r```/```--region```        | str   | yes  | NA | Genomic region in format "chrom:start-end". |
| ```-s```/```--samples```       | str   | no   | NA | Comma-separated list of samples to include or file with one sample per line. |
| ```-w```/```--window_size```   | int   | no   | 1000000 | Window size in base pairs (bp) [default: 1000000]. |
| ```-i```/```--increment```     | int   | no   | 10000 | Step size in base pairs (bp). [default: 10000]. |
| ```-m```/```--min_maf```       | float | no   | 0.01 | Minor allele frequency threshold [default: 0.01]. |
| ```-p```/```--polarize```      | str   | no   | auto | Sign polarization strategy ("auto"/"guide_samples" or "skip") [default: "auto"]. |
| ```-g```/```--guide_samples``` | str   | no   | NA |  Applies only if "guide_samples" is selected for ```-p```/```--polarize```: One or more (-> comma-separated list) samples to guide PC sign polarization. |
</sup></sub>


# ```winpca pcangsd```

# ```winpca polarize```

# ```winpca flip```

# ```winpca chromplot```

# ```winpca genomeplot```