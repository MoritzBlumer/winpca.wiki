# WinPCA run using called genotypes from a VCF file (```winpca pca```)

Below is an example of a typical WinPCA run. We will be using VCF of XX _Anopheles gambiae_ individuals, derived from the [publicly available phase 2 dataset of the Ag1000G project](https://www.malariagen.net/data_package/ag1000g-phase-2-ar1/).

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






# WinPCA run using genotype likelihoods from a BEAGLE file (```winpca pcangsd```)



# Re-polarizing PC data using guide samples (```winpca polarize```)



# Harmonizing PC polarization within and between chromosomes (```winpca flip```)


# Creating interactive plots of PC1, PC2 and SNP heterozygosity (per chromosome)


# Creating a genome-wide interactive plot of PC1