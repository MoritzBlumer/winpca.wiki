# Input files

_An example for each input file type is included in ```test_data/input file```._

## VCF

Please follow the latest [official specifications for VCF format](https://samtools.github.io/hts-specs/). The last header line is used to infer sample IDs. Fields 1 and 2 are expected to be chromosome and position. The genotype field is expected to contain GT-formatted genotypes for ```winpca pca```, or GL- or PL-formatted genotype likelihoods for ```winpca pcangsd```. VCF files can be optionally gzipped/bgzipped.

<br>

## BEAGLE
To generate a compatible BEAGLE file, follow the [ANGSD instructions](http://www.popgen.dk/angsd/index.php/Beagle_input).
The first field (marker column) must be formatted accordingly ({chromosome}_{position}), because WinPCA uses {position} to infer chromosomal coordinates. Fields 2 and 3 are ignored and could be filled with dummy data. The remaining fields are genotype likelihoods (GL), three columns per sample. BEAGLE files can be optionally gzipped/bgzipped.

_Here is an example:_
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
chr1_87770   3         0         0       24      221     0       24      246     0       63      255
chr1_93309   2         0         0       21      132     0       18      143     0       15      134
```

<br>


## Custom TSV input file formats

In addition to VCF/BEAGLE, a custom TSV format similar is accepted for GT, GL and PL data. A single header line containing CHROM, POS and sample names is expected. Accordingly, fields 1 and 2 are expected to contain chromosome and position, and all remaining 

```
CHROM   POS     ind_1   ind_2   ind_3   ind_4   ind_5   ind_6
chr1    69964   0       0       0       0       0       0
chr1    70381   0       1       1       1       0       1
chr1    74191   0       0       0       0       0       0
chr1    83728   0       0       0       0       0       0
chr1    86817   0       0       0       0       0       0
chr1    87124   0       0       0       0       0       0
chr1    87362   0       0       0       0       0       0
chr1    87602   0       0       0       0       0       0
```

It always expects fields one and 2 to be chromosome and position, followed by 
