# Program overview

WinPCA is structured into different methods that can be sequentially executed to run windowed PC analyses, process results and to create interactive plots.
Methods are invoked by typing ```winpca {method}```. A manual page for each method is available via ```winpca {method} -h```.

```winpca pca``` performs the windowed PC analyses on genotype or genotype likelihood data, respectively. When processing genotype likelihoods, core functions from [PCAngsd](https://github.com/Rosemeis/pcangsd) are employed, otherwise [scikit-allel](https://github.com/cggh/scikit-allel) is used for principal component analysis. ```winpca polarize``` attempts to harmonize the signs of the window's PCs along a chromosome (by default, it is invoked by ```winpca pca``` but it can also be applied independently). ```winpca flip``` can reflect PC sign for an entire chromosome, or for specific windows and is useful to refine polarization manually. ```winpca chromplot``` takes existing results from a ```winpca```run and (with [plotly](https://plotly.com/python/)) creates interactive plots for PC1 or PC2 which can be optionally annotated with metadata (e.g. sampling location, sequencing depth, ...) for a single chromosome. ```winpca genomeplot``` similarly generates a compound plot for multiple input chromosomes.


# Conventions:
* genomic regions must always be specified in the format chrom:start-end, "chrom" being the sequence ID in the variant file (e.g. the CHROM column in a VCF), "start" being the start position and "end" the end position. To perform a WinPCA analysis for a an entire chr1 of size 12,562,894 bp, specify chr1:1-12562894.
# ```winpca pca```

<sub><sup>

## positional arguments

VARIANT_FILE
    Relative or absolute path an optionally gzipped (.gz) input file containing variants. Variants may be hard-called genotypes (GT), genotype likelihoods (GL) or phred-scaled genotype likelihoods (PL). GT, GL or PL are supported for VCF or TSV input files, while BEAGLE files are expected to contain GL formatted likelihoods. Please refer to [File Format Specifications](https://github.com/MoritzBlumer/winpca/wiki/File-format-specifications) for more details.

REGION
    Genomic region. Region must be specified in the format chrom:start-end, "chrom" being the sequence ID in the variant file (e.g. the CHROM column in a VCF), "start" being the start position and "end" the end position. To perform a WinPCA analysis for a an entire chr1 of size 12,562,894 bp, specify chr1:1-12562894. Alternatively, only a part of chromosome can be specified.

# ```winpca polarize```

# ```winpca flip```

# ```winpca chromplot```

# ```winpca genomeplot```