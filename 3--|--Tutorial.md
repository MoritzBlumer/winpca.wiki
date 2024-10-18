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
The ```winpca pca``` subcommand serves to compute principal components in windows along the genome. It has to be executed separately per chromosome (or scaffold/contig). Let's first have a look at the help text by typing ```winpca pca -h```:
```
usage: winpca pca [-h] [-s] [-w] [-i] [-m] [-p] [-g] [-v] [-t] <VARIANT_FILE> <REGION> <PREFIX>

positional arguments:
  <VARIANT_FILE>        Path to variant file (optionally gzipped VCF, TSV or BEAGLE; see documentation for input file specifications).
  <REGION>              Genomic region in format "chrom:start-end".
  <PREFIX>              Prefix for this run, i.e. prefix for all results generated in this WinPCA analysis.

optional arguments:
  -h, --help            show this help message and exit
  -s, --samples         Comma-separated list of samples to include or file with one' ' sample per line.
  -w, --window_size 
                        Window size in base pairs (bp) [default: 1000000].
  -i, --increment       Step size in base pairs (bp). [default: 10000].
  -m, --min_maf         Minor allele frequency threshold [default: 0.01].
  -p, --polarize        Sign polarization strategy ("auto", "guide_samples" or "skip") [default: "auto"].
  -g, --guide_samples 
                        Applies only if "guide_samples" is selected for -p/--polarize: One or more (-> comma-separated list) samples to guide PC sign polarization.
  -v, --var_format      Variant format ("GT", "GL", "PL") [default: GT]. GL/PL invoke PCAngsd usage.
  -t, --threads         Number of threads [default: 2]. Multithreading is only used when invoking PCAngsd, i.e. when inputting GL/PL variants.
```

We must specify at least the path to the variant file, the region and a prefix for the output files. Additionally, we might want to include only a subset of samples that are in the variant file (```-s```), adjust the window size or step size (```-w```and ``-i```), change the default minor allele frequency threshold (```-m```) or polarize using a guide sample (```-p``` + ```-g```). Let's for now stick with the default parameters and specify variant file, region (even if we want to include the whole chromosome) and a prefix for the output files (let's just use the chromosome name).
For chromosome 2L of size [... fill in ... ], this could be achieved by the following prompt: 
```
CHROM=2L
SIZE=[ ... fill in ... ]
winpca pca anopheles.vcf.gz ${CHROM}:1-${SIZE} $CHROM
```

To achieve the same for all five chromosomes, we can do this in a loop, parsing chromosome names and sizes from the provided ```anopheles.chrom_sizes.tsv```:
```
while IFS= read -r line ; do
  CHROM=$(echo "$line" | cut -f1)
  SIZE=$(echo "$line" | cut -f2)
  winpca pca anopheles.vcf.gz ${CHROM}:1-${SIZE} $CHROM" 
done < <(cat anopheles.chrom_sizes.tsv)
```



while IFS= read -r line ; do
  CHROM=$(echo "$line" | cut -f1)
  SIZE=$(echo "$line" | cut -f2)
  slurmer \
    "winpca chromplot anopheles.vcf.gz ${CHROM}:1-${SIZE} -g stem_color --n -m datasets/303_quinoa/quinoa.metadata.tsv -i 5 -f PDF,HTML" \
    chromplot_303_quinoa_${chrom} 01:00:00 3 1 1 icelake-himem
done < <(cat datasets/303_quinoa/quinoa.chrom_sizes.tsv)

```