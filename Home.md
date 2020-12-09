# PowerBacGWAS: Power calculations for Bacterial GWAS

# Installation
PowerBacGWAS consists of a set of python scripts that should work provided that all required dependencies below (both python modules and software) are installed in your local machine.

Download the latest release from this github repository or clone it.

`git clone https://github.com/francesccoll/powerbacgwas/`

## Required dependencies

### Software
* [Python3](https://www.python.org/) version >= 3.6.9
* [pastml](https://github.com/evolbioinfo/pastml) version >= 1.9.20
* [plink](https://zzz.bwh.harvard.edu/plink/download.shtml) version >= PLINK v1.90b6.17 64-bit (28 Apr 2020)
* [GCTA](https://cnsgenomics.com/software/gcta/#Download) version >= version 1.93.2
* [pyseer](https://github.com/mgalardini/pyseer) version >= pyseer 1.3.7-dev
* [bcftools](https://github.com/samtools/bcftools/releases/) version >= 1.9
* [bgzip](https://github.com/samtools/htslib/releases/) version >= 1.9
* [tabix](https://github.com/samtools/tabix) version >= 1.9

### Python Modules
* [cyvcf2] (https://github.com/brentp/cyvcf2) version >= 0.20.8
* scipy version >= 1.5.4
* numpy version >= 1.19.4
* pandas version >= 1.1.4
* PyVCF version >= 0.6.8

### From Source

### Docker

# Usage: steps

## Overview
![PowerBacGWAS scripts](https://github.com/francesccoll/powerbacgwas/blob/main/images/pipeline_flowchart.v2.pdf)

## Data pre-processing steps
Three input files are needed to run the PowerBacGWAS pipeline:
* a multi-sample VCF file
* a Roary-formatted pan-genome CSV file
* a phylogenetic tree in Newick format

These input files need to be pre-processed and re-formatted to make them compliant with PowerBacGWAS scripts.

The format of the VCF file can be checked using the script prepare_vcf_file.py which will make sure multi-allelic sites are split, variant identifiers (ID VCF field) are included and genotypes (GT VCF field) are converted to haploid format.



## Ancestral state reconstruction

## Running power calculations 

### Individual variants GWAS

### Burden testing GWAS

### Pan-genome GWAS
