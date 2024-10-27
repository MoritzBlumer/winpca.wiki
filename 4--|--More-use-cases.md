# Disclaimer
Below is the source code used to generate Fig. 1 from our recent [preprint](LINK). All data must be downloaded from public databases as described below. Even though all analyses should be reproducible by following the below instructions, we recommend complete the [tutorial](https://github.com/MoritzBlumer/winpca/wiki/3--%7C--Tutorial) first. Some of the below analyses require increased computational resources and may not be feasible to run on a personal computer. All commands listed below are relative to your current working directory and could theoretically be run like a BASH script.

## 4.0  |  Auxiliary files and setup
Some auxiliary files (e.g. metadata, chromosome sizes) are available for download and are derived from the linked repositories and publications. First, download these prepared files:
```
# set up a directory which will contain all analyses
mkdir -p use_cases

# fetch auxiliary files
wget -O use_cases/aux [**LINK**]
```

## 4.1  |  Divergence landscape among 2,504 humans (Data from the 1000 Genomes project)

To get started, download and .
```
git clone https://github.com/MoritzBlumer/winpca_tutorial
cd winpca_tutorial
```

## 4.2  |  Genetic structure and a putative inversion in _Cannabis sativa_

First, download the VCF and metadata from Dryad.
```
# create a directory
mkdir -p 110_cannabis

# fetch VCF
wget -O 110_cannabis/cannabis.vcf.gz https://datadryad.org/stash/downloads/file_stream/844426

# fetch metadata
```

Run windowed PCA chromosome-wise:
```
while IFS= read -r line ; do
  chrom=$(echo "$line" | cut -f1)
  size=$(echo "$line" | cut -f2)
  winpca pca 110_cannabis/cannabis.vcf.gz ${chrom}:1-${size} datasets/110_cannabis/${chrom}
done < <(cat datasets/110_cannabis/cannabis.chrom_sizes.tsv)
```

Re-polarize with a guide sample (COA)
```
GUIDE_SAMPLE= COA
while IFS= read -r line ; do
  chrom=$(echo "$line" | cut -f1)
  winpca polarize datasets/110_cannabis/${chrom} -c 1 -p guide_samples -g $GUIDE_SAMPLE
done < <(cat datasets/110_cannabis/cannabis.chrom_sizes.tsv)
```

Flip specific windows and chromosomes
```
winpca flip 110_cannabis/01 -w datasets/110_cannabis/01.flip.lst
winpca flip 110_cannabis/02 -w datasets/110_cannabis/02.flip.lst
winpca flip 110_cannabis/03 -w datasets/110_cannabis/03.flip.lst
winpca flip 110_cannabis/04 -w datasets/110_cannabis/04.flip.lst
winpca flip 110_cannabis/05 -w datasets/110_cannabis/05.flip.lst
winpca flip 110_cannabis/06 -w datasets/110_cannabis/06.flip.lst
winpca flip 110_cannabis/07 -w datasets/110_cannabis/07.flip.lst
winpca flip 110_cannabis/08 -w datasets/110_cannabis/08.flip.lst
winpca flip 110_cannabis/09 -w datasets/110_cannabis/09.flip.lst
winpca flip 110_cannabis/10 -w datasets/110_cannabis/10.flip.lst
```
