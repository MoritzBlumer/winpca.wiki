# 2.1 &nbsp;| &nbsp; Input files

_An example for each input file type is included in ```test_data/input file```._
<br>

## VCF
Please adhere to the latest [official specifications for VCF format](https://samtools.github.io/hts-specs/). The last header line is used to infer sample IDs. Fields 1 and 2 are expected to be chromosome and position. The genotype field is expected to contain GT-formatted genotypes for ```winpca pca```, or GL- or PL-formatted genotype likelihoods for ```winpca pcangsd```. VCF files files may be gzip/bgzip compressed. For orientation on how to generate a VCF, consider using our [Snakemake workflow](https://github.com/bef22/alignment_snakemake).

_Example of a VCF file with GT and PL fields:_
```
##fileformat=VCFv4.2
##FILTER=<ID=PASS,Description="All filters passed">
##contig=<ID=chr1,length=33145951>
##FORMAT=<ID=PL,Number=G,Type=Integer,Description="List of Phred-scaled genotype likelihoods">
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
##ALT=<ID=*,Description="Represents allele(s) other than observed.">
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  ind_1   ind_2   ind_3
chr1    69964   .       G       T       1       PASS    .       GT:PL   0/0:0,15,172    0/0:0,18,186    0/0:0,51,255
chr1    70381   .       G       T       1       PASS    .       GT:PL   0/0:0,90,255    0/1:37,0,200    0/1:48,0,166
chr1    74191   .       C       T       1       PASS    .       GT:PL   0/0:0,9,80      0/0:0,27,224    0/0:0,45,255
chr1    83728   .       T       C       1       PASS    .       GT:PL   0/0:0,6,58      0/0:0,9,95      0/0:0,33,255
chr1    86817   .       C       T       1       PASS    .       GT:PL   0/0:0,27,245    0/0:0,24,241    0/0:0,48,255
chr1    87124   .       T       A       1       PASS    .       GT:PL   0/0:0,27,240    0/0:0,36,255    0/0:0,42,255
chr1    87362   .       G       A       1       PASS    .       GT:PL   0/0:0,18,166    0/0:0,27,255    0/0:0,27,198
chr1    87602   .       T       G       1       PASS    .       GT:PL   0/0:0,18,174    0/0:0,39,255    0/0:0,75,255
[...]
```
<br>

## BEAGLE
To generate a compatible BEAGLE file, follow the [ANGSD instructions](https://www.popgen.dk/angsd/index.php/Genotype_Likelihoods#Output_genotype_likelihoods).
The first field (marker column) must be formatted accordingly ({chromosome}_{position}), because WinPCA uses {position} to infer chromosomal coordinates. Fields 2 and 3 are ignored and could be filled with dummy data. The remaining fields are genotype likelihoods (GL), three columns per sample. BEAGLE files may be gzip/bgzip compressed.

_Example of a BEAGLE file:_
```
marker       allele1   allele2   ind_1   ind_1   ind_1   ind_2   ind_2   ind_2   ind_3   ind_3   ind_3
chr1_69964   0         3         0       15      172     0       18      186     0       51      255
chr1_70381   2         3         0       90      255     37      0       200     48      0       166
chr1_74191   2         3         0       9       80      0       27      224     0       45      255
chr1_83728   2         3         0       6       58      0       9       95      0       33      255
chr1_86817   1         2         0       27      245     0       24      241     0       48      255
chr1_87124   2         0         0       27      240     0       36      255     0       42      255
chr1_87362   1         2         0       18      166     0       27      255     0       27      198
chr1_87602   0         3         0       18      174     0       39      255     0       75      255
[...]
```
<br>

## Custom TSV input file formats

In addition to VCF/BEAGLE, a custom TSV format is accepted for GT, GL and PL data. A single header line containing CHROM, POS and sample names is expected. Accordingly, fields 1 and 2 are expected to contain chromosome and position, and all remaining fields are either biallelic variants (one per sample, encoded as 0=ref, 1=het, 2=alt, -1=missing) or three GL or PL genotype likelihood values per sample. TSV files may be gzip/bgzip compressed.

_Example of GT TSV file:_
```
CHROM   POS     ind_1   ind_2   ind_3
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
CHROM   POS     ind_1   ind_1   ind_1   ind_2   ind_2   ind_2   ind_3   ind_3   ind_3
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
A metadata file may be specified with the ```winpca chromplot``` or ```winpca genomeplot``` subcommands. The file is expected to have a single header line with column names, and the first column must contain the same sample IDs used in the variant file. All information contained in the metadata file will be included as hover display items in HTML output plots. Thus, it may be in the interest of the user to limit metadata fields to relevant information to avoid overloading the hover display boxes (i.e. don't include long file paths). When specifying a metadata column name as group ```-g``` with one of the plotting functions, samples will be grouped by their value in that column and groups will share the same color in the output plot (colors and plotting order can be controlled with ```-c```).
A metadata file for the three samples in the above exemplary variant files could look like this:
```
sample_id  species    country  coverage
ind_1      species_1  Spain     20X
ind_2      species_2  Finland   22X
ind_3      species_1  UK        18X
``` 

<br>

# 2.2 &nbsp;| &nbsp; Output files

```winpca``` generates two types of tab-separated data files per run: _window stats_ and _per-sample data_ files. Additionally, plots in HTML and/or PDF format can be generated with ```winpca chromplot``` and ```winpca genomeplot```.
<br>

## _Per sample data_ files
Four files containing _per-sample data_: ```{prefix}.pc_1.tsv.gz``` contains _per sample_ PC 1 values, ```{prefix}.pc_2.tsv.gz``` contains PC 2 values , ```{prefix}.hets.tsv.gz``` contains the number of heterozygous sites per window and ```{prefix}.miss.tsv.gz``` contains the number of missing variants per window. They all have the same format where rows are the genomic position (=midpoint of the window) and columns are individual samples.

_Example of a per sample file:_ ```{prefix}.pc_1.tsv.gz```:
```
pos       ind_1                ind_2                ind_3
500000    4.119209289550781    -3.348874092102051   -1.9843759536743164
600000    -5.760398387908936   2.489343881607056    0.7368931174278259
700000    1.89533805847168     -3.235313892364502   0.8967804908752441
800000    1.0538605451583862   -4.05495023727417    0.7026004195213318
900000    0.9220624566078186   -4.136503219604492   0.6692286729812622
1000000   2.61509108543396     -5.914407730102539   -0.1224042624235153
1100000   8.6127347946167      -5.499251842498779   -1.3146876096725464
1200000   -10.686079025268556  4.843250274658203    1.2329206466674805
[...]
```
<br>

## _Window stats_ file
One _window stats_ file is created for each run, called ```{prefix}.stat.tsv.gz```. It contains 5 columns: (1) window midpoint/pos, (2) window index, (3) the number of included variants, (4) the percentage of variance explained by PC1, and (5) the percentage of variance explained by PC 2.

_Example of _window stats_ file:_ ```{prefix}.stat.tsv.gz```:
```
pos       w_idx  n_var  pc_1_ve  pc_2_ve
500000    0      25     28.69    26.41
600000    1      26     26.97    24.16
700000    2      37     29.72    21.58
800000    3      41     30.44    20.53
900000    4      45     32.44    20.57
1000000   5      50     32.06    19.79
1100000   6      56     34.15    22.15
1200000   7      63     33.1     23.02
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
