# Input files

## VCF

Please follow the latest [official specifications for VCF format](https://samtools.github.io/hts-specs/). WinPCA ignores the header, then, fields 1 and 2 are expected to be chromosome and position. The genotype field is expected to contain GT-formatted genotypes for ```winpca pca```, or GL- or PL-formatted genotype likelihoods for ```winpca pcangsd```.


## BEAGLE
To generate a compatible BEAGLE file, follow the [ANGSD instructions](http://www.popgen.dk/angsd/index.php/Beagle_input).
The first field (marker column) must be formatted accordingly ({chromosome}_{position}), because WinPCA uses {position} to infer chromosomal coordinates. Fields 2 and 3 are ignored and could be filled with dummy data. The remaining fields are genotype likelihoods (GL), three columns per sample.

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


