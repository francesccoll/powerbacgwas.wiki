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
Input files, steps and scripts used to implement PowerBacGWAS pipeline:
![PowerBacGWAS scripts](https://github.com/francesccoll/powerbacgwas/blob/main/images/pipeline_flowchart.wiki.png)


## Data pre-processing steps
Three input files are needed to run the PowerBacGWAS pipeline:
* a multi-sample VCF file
* a Roary-formatted pan-genome CSV file
* a phylogenetic tree in Newick format

These input files need to be pre-processed and re-formatted to make them compliant with PowerBacGWAS scripts.

The dataset _efm_clade_ and associated files will be used to show how data pre-processing scripts are used.

First, the format of the VCF file can be checked using the script _prepare_vcf_file.py_ which will make sure multi-allelic sites are split, variant identifiers (ID VCF field) are included and genotypes (GT VCF field) are converted to haploid format.

`python3 ./scripts/prepare_vcf_file.py --input_vcf ./data/efm_clade.vcf.gz --output_vcf ./data/efm_clade.reformatted.vcf`

The internal nodes of the phylogenetic tree need to be annotated, i.e. labelled with unique identifiers, using the script annotate_nodes_newick.pl.

`perl ./scripts/annotate_nodes_newick.pl ./data/efm_clade.tree.nwk node outtree`

`mv outtre ./data/efm_clade.tree.annotated.nwk`

Because of the use of PastML tool in the pipeline, VCF and Roary-formatted files need be converted to a CSV file compatible with PastML (https://pastml.pasteur.fr/help) using _vcf_to_pastml_matrix.py_ and _roary_to_pastml_matrix.py_ scripts, respectively.

`python3 ./scripts/vcf_to_pastml_matrix.py --input_vcf ./data/efm_clade.reformatted.vcf.gz --output_table ./data/efm_clade.vcf.pastml.csv`

`gunzip ./data/efm_clade.roary.Rtab.gz`

`python3 ./scripts/roary_to_pastml_matrix.py --gene_presence_absence ./data/efm_clade.roary.Rtab --input_format 2 --output_table ./data/efm_clade.roary.pastml.csv`

Because of the use of PLINK tool in the pipeline, VCF and Roary-formatted files need be converted to PLINK binary PED files (https://www.cog-genomics.org/plink/2.0/input#bed) using the scripts _vcf_to_plink_files.py_ and _roary_to_plink_files.py_. PLINK input-formatted files are needed to run GCTA phenotype simulations.

`python3 ./scripts/vcf_to_plink_files.py --input_vcf ./data/efm_clade.reformatted.vcf.gz --output_prefix ./data/efm_clade`

`python3 ./scripts/roary_to_plink_files.py --gene_presence_absence ./data/efm_clade.roary.Rtab --input_format 2 --output_prefix ./data/efm_clade.roary`

## Ancestral state reconstruction

## Running power calculations 

### Individual variants GWAS

### Burden testing GWAS

### Pan-genome GWAS
