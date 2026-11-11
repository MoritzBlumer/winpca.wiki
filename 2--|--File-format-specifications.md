# 2.1 &nbsp;| &nbsp; Input files

<br>

## VCF
Please adhere to the latest [official specifications for VCF format](https://samtools.github.io/hts-specs/). The last header line is used to infer sample IDs. Fields 1 and 2 are expected to be chromosome and position. The genotype field is expected to contain GT-formatted genotypes or GL/PL-formatted genotype likelihoods. VCF files may be gzip/bgzip compressed. For orientation on how to generate a VCF, consider using our [Snakemake workflow](https://github.com/bef22/alignment_snakemake).

_Example of a VCF file with GT and PL fields:_
```
##fileformat=VCFv4.2
##FILTER=<ID=PASS,Description="All filters passed">
##contig=<ID=chr1,length=33145951>
##FORMAT=<ID=PL,Number=G,Type=Integer,Description="List of Phred-scaled genotype likelihoods">
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
##ALT=<ID=*,Description="Represents allele(s) other than observed.">
#CHROM   POS     ID   REF   ALT   QUAL   FILTER   INFO   FORMAT   ind_1          ind_2          ind_3          [...]
chr1     69964   .    G     T     1      PASS     .      GT:PL    0/0:0,15,172   0/0:0,18,186   0/0:0,51,255
chr1     70381   .    G     T     1      PASS     .      GT:PL    0/0:0,90,255   0/1:37,0,200   0/1:48,0,166
chr1     74191   .    C     T     1      PASS     .      GT:PL    0/0:0,9,80     0/0:0,27,224   0/0:0,45,255
chr1     83728   .    T     C     1      PASS     .      GT:PL    0/0:0,6,58     0/0:0,9,95     0/0:0,33,255
chr1     86817   .    C     T     1      PASS     .      GT:PL    0/0:0,27,245   0/0:0,24,241   0/0:0,48,255
chr1     87124   .    T     A     1      PASS     .      GT:PL    0/0:0,27,240   0/0:0,36,255   0/0:0,42,255
chr1     87362   .    G     A     1      PASS     .      GT:PL    0/0:0,18,166   0/0:0,27,255   0/0:0,27,198
chr1     87602   .    T     G     1      PASS     .      GT:PL    0/0:0,18,174   0/0:0,39,255   0/0:0,75,255
[...]
```
<br>

## BEAGLE
To generate a compatible BEAGLE file, follow the [ANGSD instructions](https://www.popgen.dk/angsd/index.php/Genotype_Likelihoods#Output_genotype_likelihoods).
The first field (marker column) must be formatted accordingly ({chromosome}_{position}), because WinPCA uses {position} to infer chromosomal coordinates. Fields 2 and 3 are ignored and could be filled with dummy data. The remaining fields are genotype likelihoods (GL), three columns per sample. BEAGLE files may be gzip/bgzip compressed.

_Example of a BEAGLE file:_
```
marker       allele1   allele2   ind_1      ind_1      ind_1      ind_2      ind_2      ind_2      ind_3      ind_3      ind_3      [...]
chr1_69964   2         3         0.969347   0.030653   0.000000   0.984398   0.015602   0.000000   0.999992   0.000008   0.000000
chr1_70381   2         3         1.000000   0.000000   0.000000   0.000199   0.999801   0.000000   0.000016   0.999984   0.000000
chr1_74191   1         3         0.888184   0.111816   0.000000   0.998009   0.001991   0.000000   0.999968   0.000032   0.000000
chr1_83728   3         1         0.799239   0.200760   0.000001   0.888184   0.111816   0.000000   0.999499   0.000501   0.000000
chr1_86817   1         3         0.998009   0.001991   0.000000   0.996035   0.003965   0.000000   0.999984   0.000016   0.000000
chr1_87124   3         0         0.998009   0.001991   0.000000   0.999749   0.000251   0.000000   0.999937   0.000063   0.000000
chr1_87362   2         0         0.984398   0.015602   0.000000   0.998009   0.001991   0.000000   0.998009   0.001991   0.000000
chr1_87602   3         2         0.984398   0.015602   0.000000   0.999874   0.000126   0.000000   1.000000   0.000000   0.000000
[...]
```
<br>

## Custom TSV input file formats

In addition to VCF/BEAGLE, a custom TSV format is accepted for GT, GL and PL data. A single header line containing CHROM, POS and sample names is expected. Accordingly, fields 1 and 2 are expected to contain chromosome and position, and all remaining fields are either biallelic variants (one per sample, encoded as 0=ref, 1=het, 2=alt, -1=missing) or three GL or PL genotype likelihood values per sample. TSV files may be gzip/bgzip compressed.

_Example of GT TSV file:_
```
CHROM   POS     ind_1   ind_2   ind_3   [...]
chr1    69964   0       0       0
chr1    70381   0       1       1
chr1    74191   0       0       0
chr1    83728   0       0       0
chr1    86817   0       0       0
chr1    87124   0       0       0
chr1    87362   0       0       0
chr1    87602   0       0       0
[...]
```

_Example of PL TSV file:_
```
CHROM   POS     ind_1   ind_1   ind_1   ind_2   ind_2   ind_2   ind_3   ind_3   ind_3   [...]
chr1    69964   0       15      172     0       18      186     0       51      255
chr1    70381   0       90      255     37      0       200     48      0       166
chr1    74191   0       9       80      0       27      224     0       45      255
chr1    83728   0       6       58      0       9       95      0       33      255
chr1    86817   0       27      245     0       24      241     0       48      255
chr1    87124   0       27      240     0       36      255     0       42      255
chr1    87362   0       18      166     0       27      255     0       27      198
chr1    87602   0       18      174     0       39      255     0       75      255
[...]
```
<br>

## Metadata file (optional)
A metadata file ```-m/--metadata``` may be specified with the ```winpca chromplot``` or ```winpca genomeplot``` subcommands. The file is expected to have a single header line with column names, and the first column must contain the same sample IDs used in the variant file. All information contained in the metadata file will be included as hover display items in HTML output plots. Thus, it may be in the interest of the user to limit metadata fields to relevant information to avoid overloading the hover display boxes (i.e. don't include long file paths). When specifying a metadata column name as group ```-g``` with one of the plotting functions, samples will be grouped by their value in that column and groups will share the same color in the output plot (colors and plotting order can be controlled with ```-c```).
A metadata file for the three samples in the above exemplary variant files could look like this:
```
sample_id   species     country   coverage
ind_1       species_1   Spain     20X
ind_2       species_2   Finland   22X
ind_3       species_1   UK        18X
``` 
<br>

## Locations file (optional)
A locations file ```-l/--locations``` may be specified with the ```winpca chromplot``` or ```winpca genomeplot``` subcommands. The file is expected to have no header line and three or four columns to specify (colored) genomic locations that will be highlighted as vertical lines or rectangles behind the main plot data. Column 1 specifies the sequence id (i.e. chromosome/contig name), columns 2 and 3 specify the start and end coordinates, respectively (they can be identical). HEX codes may be provided via the optional 4th column; otherwise, if only specifying coordinates, the default color (red/#ff0000) is used. Any column beyond the 4th will be ignored. Features are plotted at 40% opacity and can therefore overlap and still be visible. Any feature shorter than 0.1% of the visualized genomic region (e.g. single base pair coordinates) will be augmented to that width to ensure visibility. Coordinates are 1-based and fully-closed ([unlike BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1)).

A locations file could look like this:
```
2L   2000000    3000000    #121ec4
2R   35198562   35198562   #1c8c38
2R   30000000   40000000   #c45c12
``` 

<br>

# 2.2 &nbsp;| &nbsp; Output files

```winpca``` generates two types of tab-separated data files per run: _window stats_ and _per-sample data_ files. Additionally, plots in HTML (interactive), PDF, SVG or PNG format can be generated with ```winpca chromplot``` and ```winpca genomeplot```.
<br>

## _Per sample data_ files
Three files containing _per-sample data_: ```{prefix}.pc_1.tsv.gz``` contains _per sample_ PC 1 values, ```{prefix}.pc_2.tsv.gz``` contains PC 2 values, ```{prefix}.hetp.tsv.gz``` contains SNP heterozygosity, i.e. the proportion of heterozygous genotype calls among all variants in the window (GT input only). They all have the same format where rows are the genomic position (=midpoint of the window) and columns are individual samples.

_Example of a per sample file:_ ```{prefix}.pc_1.tsv.gz```:
```
pos       ind_1     ind_2    ind_3   [...]
500000    4.119     -3.349   -1.984
600000    -5.761    2.489    0.737
700000    1.895     -3.235   0.897
800000    1.054     -4.055   0.703
900000    0.922     -4.137   0.669
1000000   2.615     -5.914   -0.122
1100000   8.613     -5.499   -1.315
1200000   -10.686   4.843    1.233
[...]
```
<br>

## _Window stats_ file
One _window stats_ file is created for each run, called ```{prefix}.stat.tsv.gz```. It contains 18 columns: (1) window midpoint/pos, (2) window index, (3) window start position, (4) window stop position, (5) window size, (6) the number of variants passing the MAF filter (7) the number of variants removed by the MAF filter, (8) the number of variants removed due to missingness [only if GT_MEAN_IMPUTE = False], (9-18) the percentage of variance explained by PC1 to PC10. With ```--wp```, a 19th column lists the positions of all variants used in each window.

_Example of _window stats_ file:_ ```{prefix}.stat.tsv.gz``` (```--wp```):
```
pos       w_idx   w_start   w_stop    w_size    n_var   n_drop_maf   n_drop_miss   pc_1_ve   pc_2_ve   [...]   pc_9_ve   pc_10_ve   win_pos
500000    0       1         1000000   1000000   27      3            0             41.72     20.59     [...]   0.62      0.47       22133,48210,69964,70381,[...]
600000    1       100001    1100000   1000000   28      3            0             40.72     20.37     [...]   0.61      0.5        104577,118342,131906,[...]
700000    2       200001    1200000   1000000   29      2            0             36.27     24.52     [...]   0.62      0.51       203318,229651,241087,[...]
800000    3       300001    1300000   1000000   28      4            0             38.37     23.67     [...]   0.58      0.47       301442,317905,350218,[...]
900000    4       400001    1400000   1000000   35      2            0             50.78     18.24     [...]   0.46      0.38       402796,415530,436671,[...]
1000000   5       500001    1500000   1000000   39      3            0             52.84     23.57     [...]   0.29      0.22       506114,521873,548302,[...]
1100000   6       600001    1600000   1000000   52      5            0             58.44     29.16     [...]   0.18      0.13       600958,612407,633120,[...]
1200000   7       700001    1700000   1000000   50      4            0             64.61     27.41     [...]   0.17      0.1        701283,724519,739804,[...]
[...]
```

<br>

## Output plots

Below are examples of chromosome (```winpca chromplot```) and genome-wide (```winpca genomeplot```) output plots. Supported export formats are HTML (interactive), PDF, SVG and PNG. Check out the tutorial to learn how to make them from scratch.

PC1 of 256 _Anopheles gambiae_ along chromosome 2L:
<img width="1462" alt="image" src="https://github.com/user-attachments/assets/8acf163c-bc0c-4374-8867-11bdb78448ed">

SNP heterozygosity of the same chromosome:
<img width="1175" alt="image" src="https://github.com/user-attachments/assets/d13ab293-d55d-474f-8b11-45fabf9dba29">

PC1 values across all five chromosomes:
<img width="1632" alt="image" src="https://github.com/user-attachments/assets/8c4111e8-0e33-446b-8eb8-98ab7349710a">
