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
  winpca pca anopheles.vcf.gz ${CHROM}:1-${SIZE} $CHROM
done < <(cat anopheles.chrom_sizes.tsv)
```

Once all runs have completed without error, the following files should be present for in the directory (```ls -1```). Have a look at the [output file format specifications](https://github.com/MoritzBlumer/winpca/wiki/2--%7C--File-format-specifications#output-files) for details.
```
2L.hetp.tsv.gz
2L.pc_1.tsv.gz
2L.pc_2.tsv.gz
2L.stat.tsv.gz
2R.hetp.tsv.gz
2R.pc_1.tsv.gz
2R.pc_2.tsv.gz
2R.stat.tsv.gz
3L.hetp.tsv.gz
3L.pc_1.tsv.gz
3L.pc_2.tsv.gz
3L.stat.tsv.gz
3R.hetp.tsv.gz
3R.pc_1.tsv.gz
3R.pc_2.tsv.gz
3R.stat.tsv.gz
anopheles.chrom_sizes.tsv
anopheles.metadata.tsv
anopheles.vcf.gz
X.hetp.tsv.gz
X.pc_1.tsv.gz
X.pc_2.tsv.gz
X.stat.tsv.gz
```

In the next step, we want to have a first look at the data by plotting them chromosome-wise. Let's start with looking at the help menu for chromosome plots (```winpca chromplot -h```):
```
usage: winpca chromplot [-h] [-p] [-m] [-g] [-c] [-i] [-f] [--n] [--r] <PREFIX> <REGION>

positional arguments:
  <PREFIX>              Prefix for this run, i.e. prefix for all results generated in this WinPCA analysis.
  <REGION>              Genomic region in format "chrom:start-end".

optional arguments:
  -h, --help            show this help message and exit
  -p, --plot_variable 
                        Specify which values to plot ("PC1", "PC2" or "het") [default: PC1].
  -m, --metadata        Path to metadata TSV where first column are sample IDs. Additional columns will be used to annotate data in HTML plot.
  -g, --groups          Metadata column for color-grouping. Requires -m/--metadata.
  -c, --colors          HEX codes (drop "#") for color groups. Check documentation for formatting instructions. Requires -g/--groups.
  -i, --interval        If set, only plot values for every nth window (10 --> 10th) [default: no interval].
  -f, --format          Output plot file format ("HTML", "PDF", "SVG" or "PNG") [default: {config.PLOT_FMT}].
  --n, --numeric        Set flag to apply a continuous color scale (requires numerical data).
  --r, --reverse        Set flag to reverse the plotting order of specified group (-g/--groups).
```

Instead of trying it out for a single chromosome, we will directly produce output for all of them in a loop. We will specify the same prefixes and regions as for the ```winpca pca``` runs, and additionally specify the provided metadata ```anopheles.metadata.tsv``` (```-m```) to determine colors in the output plots. We specify 'species', which is the name of a metadata column, for the ```-g```argument, to prompt the program to color samples by species. Additionally, we specify a HEX code for each species present in the metadata column using option ```-c``` (if not specifying HEX codes, default colors are used). Furthermore, since this is for initial exploration of the results, we plot only every 10th window to reduce compute time and file size. Per default, PC1 is plotted and and the output format is HTML (this can be changed with options ```-p``` and ```-f```).
```
# set colors
COLORS='colluzzii:4287f5,gambiae:48a14b'
while IFS= read -r line ; do
  CHROM=$(echo "$line" | cut -f1)
  SIZE=$(echo "$line" | cut -f2)
  winpca chromplot $CHROM" ${CHROM}:1-${SIZE} -m anopheles.metadata.tsv -g species -c $COLORS -i 10
done < <(cat anopheles.chrom_sizes.tsv)
```

After successful completion, an HTML file should have been created, where each individual is represented by a line, and colors correspond with species. The small panel on top shows the percentage of variance explained by each individual.



[...]

Let's check out if there are changes in SNP heterozygosity as well – we would expect increased heterozygosity in inversion regions for individuals that are inversion-heterozygous and therefore carry one copy of each divergent haplotype. From our existing data we plot SNP heterozygosity, which is stored per sample in the ```*.hetp.tsv.gz files (= number of heterozygous sites scaled by the total number of variants). Let's plot this for the whole genome using the ```genomeplot``` method and specifying 'het' as plot variable (```-p```) and the same $colors we defined earlier:
```
# compile comma-separated list of chromosomes
CHROMS=$(cut -f1 anopheles | tr '\n' ',' | sed 's/.$//')

# plot genome-wide SNP heterozygosity
  winpca genomeplot $CHROM" ${CHROM}:1-${SIZE} -m anopheles.metadata.tsv -g species -c colluzzii:4287f5,gambiae:48a14b -i 100 -p het
done < <(cat anopheles.chrom_sizes.tsv)
```

