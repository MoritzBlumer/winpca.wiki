## Disclaimer
Below is the source code used to generate Fig. 1 from our recent [preprint](LINK). All data must be downloaded from public databases as described below. Even though all analyses should be reproducible by following the below instructions, we recommend complete the [tutorial](https://github.com/MoritzBlumer/winpca/wiki/3--%7C--Tutorial) first. Some of the below analyses require increased computational resources and may not be feasible to run on a personal computer. All commands listed below are relative to your current working directory and could theoretically be run like a BASH script.

## Auxiliary files and setup
Some auxiliary files (e.g. metadata, chromosome sizes) are available for download and are derived from the linked repositories and publications. First, download these prepared files:
```
# set up and enter directory
mkdir -p use_cases
cd use_cases

# fetch auxiliary files
wget -O aux [**LINK**]
```

## 4.1 &nbsp;| &nbsp; Divergence landscape among 2,504 humans 
### Data from the [1000 Genomes project](https://www.internationalgenome.org/data-portal/data-collection/30x-grch38)

To get started, download and .
```
git clone https://github.com/MoritzBlumer/winpca_tutorial
cd winpca_tutorial
```

## 4.2  |  Genetic structure and a putative inversion in _Cannabis sativa_ 
### Data from [Ren et al. (2021)](https://www.science.org/doi/10.1126/sciadv.abg2286)

First, download the VCF from Dryad:
```
# create a directory
mkdir -p 110_cannabis

# fetch VCF
wget -O 110_cannabis/cannabis.vcf.gz https://datadryad.org/stash/downloads/file_stream/844426
```

Run windowed PCA chromosome-wise:
```
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  SIZE=$(echo "$LINE" | cut -f2)
  winpca pca 110_cannabis/cannabis.vcf.gz ${CHROM}:1-${SIZE} 110_cannabis/${CHROM}
done < <(cat aux/cannabis.chrom_sizes.tsv)
```

Re-polarize with a guide sample (COA):
```
GUIDE_SAMPLE=COA
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  winpca polarize 110_cannabis/${CHROM} -c 1 -p guide_samples -g $GUIDE_SAMPLE
done < <(cat aux/cannabis.chrom_sizes.tsv)
```

Flip specific windows/chromosomes using provided files:
```
winpca flip 110_cannabis/01 -w aux/cannabis.01.flip.lst
winpca flip 110_cannabis/02 -w aux/cannabis.02.flip.lst
winpca flip 110_cannabis/03 -w aux/cannabis.03.flip.lst
winpca flip 110_cannabis/04 -w aux/cannabis.04.flip.lst
winpca flip 110_cannabis/05 -w aux/cannabis.05.flip.lst
winpca flip 110_cannabis/06 -w aux/cannabis.06.flip.lst
winpca flip 110_cannabis/07 -w aux/cannabis.07.flip.lst
winpca flip 110_cannabis/08 -w aux/cannabis.08.flip.lst
winpca flip 110_cannabis/09 -w aux/cannabis.09.flip.lst
winpca flip 110_cannabis/10 -w aux/cannabis.10.flip.lst
```

Plot chromosome-wise:
```
# set plot colors
COLORS='basal_cannabis:3884e0,hemp_type:bd4840,drug_type:178f2d,drug_type_feral:9ad134'

# plot
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  SIZE=$(echo "$LINE" | cut -f2)
  winpca chromplot 110_cannabis/${CHROM} ${CHROM}:1-${SIZE} -g clade -m aux/cannabis.metadata.tsv -f PDF,HTML -i 5 -c $COLORS
done < <(cat aux/cannabis.chrom_sizes.tsv)
```

Plot genome-wide:
```
# compile comma-separated list of chromosomes
CHROMS=$(cut -f1 aux/cannabis.chrom_sizes.tsv | tr '\n' ',' | sed 's/.$//')

# plot
winpca genomeplot 110_cannabis/ $CHROMS -g clade -m aux/cannabis.metadata.tsv -i 50 -f PDF,HTML -c $COLORS
```

Increased resolution scan of the chromosome 9 inversion:
```
# set PREFIX,CHROM, REGION 
PREFIX=chr9_inv
CHROM=09
REGION=${CHROM}:1-10000000

# run windowed PCA
winpca pca 110_cannabis/cannabis.vcf.gz $REGION 110_cannabis/${PREFIX} -w 500000 -i 50000

# reflect results to be consistent with the genome-wide plot
winpca flip $REGION 110_cannabis/${PREFIX} --r

# plot
winpca chromplot 110_cannabis/${NAME} 09:1-9000000 -g clade -m aux/cannabis.metadata.tsv -c $COLORS -f HTML,PDF
```

<br/>

## 4.3  |  Recombination suppression in a cichlid cross
### Data from [Blumer et al. (2024)](https://www.biorxiv.org/content/10.1101/2024.07.28.605452v1.abstract)

Download the VCF:
```
# create a directory
mkdir -p 291_cichlids

# fetch VCF
wget -O 291_cichlids/cichlids.vcf.gz [**LINK**]
```

Run windowed PCA chromosome-wise:
```
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  SIZE=$(echo "$LINE" | cut -f2)
  winpca pca 291_cichlids/cichlids.vcf.gz ${CHROM}:1-${SIZE} 291_cichlids/${CHROM}
done < <(cat aux/cichlids.chrom_sizes.tsv)
```

Re-polarize with a guide sample (2021cicX11218981):
```
GUIDE_SAMPLE=2021cicX11218981
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  winpca polarize 291_cichlids/${CHROM} -c 1 -p guide_samples -g $GUIDE_SAMPLE
done < <(cat aux/cichlids.chrom_sizes.tsv)
```

Flip specific windows/chromosomes:
```
winpca flip 291_cichlids/chr1 --r -w 39500000-40650000
winpca flip 291_cichlids/chr3 --r -w 500000-1700000,2750000-6950000,31800000-51800000 
winpca flip 291_cichlids/chr5 --r  
winpca flip 291_cichlids/chr7 --r  
winpca flip 291_cichlids/chr9 --r
winpca flip 291_cichlids/chr12 -w 37650000-38100000
winpca flip 291_cichlids/chr10 --r
winpca flip d291_cichlids/chr14 -w 34150000-34850000 
winpca flip 291_cichlids/chr19 --r  -w 27650000-30350000
winpca flip 291_cichlids/chr20 --r  
```

Plot chromosome-wise:
```
# set plot colors
COLORS='F3:7a7a7a,F2:ababab,F1:5a7ce8,G0_F:f08018,G0_M:109410'

# plot
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  SIZE=$(echo "$LINE" | cut -f2)
  winpca chromplot 291_cichlids/chr${CHROM} chr${CHROM}:1-${SIZE} -g generation -m aux/cichlids.metadata.tsv -f PDF,HTML -i 5 -c $COLORS
done < <(cat aux/cichlids.chrom_sizes.tsv)
```

Plot genome-wide:
```
# compile comma-separated list of chromosomes
CHROMS=$(cut -f1 aux/cichlids.chrom_sizes.tsv | tr '\n' ',' | sed 's/.$//')

# plot
winpca genomeplot 291_cichlids/ $CHROMS -g generation -m aux/cichlids.metadata.tsv -i 50 -f PDF,HTML -c $COLORS
```

<br/>

## 4.4  |  Mosaic genome of a recent mouse hybrid
### Data from [Quiroga-Carmona et al. (2024)](https://www.biorxiv.org/content/10.1101/2024.08.31.610610v2.full)

Fetch autosomal BEAGLE files:
```
# create a directory
mkdir -p 71_phyllotis

# fetch VCF
wget -O 71_phyllotis/chr1.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr2.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr3.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr4.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr5.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr6.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr7.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr8.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr9.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr10.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr11.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr12.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr14.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr15.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr16.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr17.beagle.gz [**LINK**]
wget -O 71_phyllotis/chr18.beagle.gz [**LINK**]
```

Run windowed PCA chromosome-wise:
```
while IFS= read -r LINE ; do
  CHROM=$(echo "$LINE" | cut -f1)
  SIZE=$(echo "$LINE" | cut -f2)
  winpca pca 71_phyllotis/${CHROM}.beagle.gz ${CHROM}:1-${SIZE} 71_phyllotis/${CHROM} -i 25000 -v GL
done < <(aux/phyllotis.chrom_sizes.tsv)
```

Flip specific windows/chromosomes:
```
winpca flip 71_phyllotis/chr2 --r
winpca flip 71_phyllotis/chr3 -w 103125000-157750000
winpca flip 71_phyllotis/chr4 -w 86175000-145300000
winpca flip 71_phyllotis/chr5 -w 83100000-147975000
winpca flip 71_phyllotis/chr6 --r
winpca flip 71_phyllotis/chr7 -w 75675000-115050000
winpca flip 71_phyllotis/chr8 -w 73900000-116275000
winpca flip 71_phyllotis/chr10 -w 69725000-106225000
winpca flip 71_phyllotis/chr11 --r
winpca flip 71_phyllotis/chr12 -w 67250000-119875000
winpca flip 71_phyllotis/chr15 -w 54125000-95500000
winpca flip 71_phyllotis/chr16 -w 49125000-87125000
winpca flip 71_phyllotis/chr19 --r
```

Plot chromosome-wise:
```
# set plot colors
COLORS='vaccarum:346beb,limatus:109410,hybrid:eb3434'

# plot
while IFS= read -r line ; do
  CHROM=$(echo "$line" | cut -f1)
  SIZE=$(echo "$line" | cut -f2)
  winpca chromplot 71_phyllotis/${CHROM} ${CHROM}:1-${SIZE} -g species -m aux/phyllotis.metadata.tsv -f PDF,HTML -i 5 -c $COLORS
done < <(cat aux/phyllotis.chrom_sizes.tsv)
```

Plot genome-wide:
```
# compile comma-separated list of chromosomes
CHROMS=$(cut -f1 aux/phyllotis.chrom_sizes.tsv | tr '\n' ',' | sed 's/.$//')

# plot
winpca genomeplot 71_phyllotis/ $CHROMS -g species -m aux/phyllotis.metadata.tsv -i 10 -f PDF,HTML -c $COLORS
```