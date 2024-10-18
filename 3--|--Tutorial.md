# Chromosomal inversions in mosquito genomes

Below is an example of a typical WinPCA run. We will be using a VCF of XX _Anopheles gambiae_ individuals, derived from the [publicly available phase 2 dataset of the Ag1000G project](https://www.malariagen.net/data_package/ag1000g-phase-2-ar1/).

First, navigate to the WinPCA tutorial subdirectory, which contains the VCF.
```
cd /path/to/winpca/tutorial
```

Lets inspect the VCF file:

```
zcat anopheles.vcf.gz | head -n 50 | less -S

[... fill in...]

```
We can learn about the reference chromosomes and their lengths contained in this file and about the variant formats. Both genotype calls (GT) and phred-scaled genotype likelihoods (PL) are present. Let's use GTs for now, but check out [...fill in...] to learn how to use WinPCA with PLs.
<br>
The ```winpca pca``` subcommand serves to compute principal components in windows along the genome. It has to be executed separately per chromosome (or scaffold/contig).