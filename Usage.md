## Quick Start  

### Step 0: Map whole-genome resequencing data of each sample to the reference genome and call SNPs. Prepare BAM and VCF files.

### Step 1: Create a working directory
Create a working directory and copy config file template (parameters.sh) and the master script (pipeline.sh) to the working directory.

### Step 2: Create a config file and parameter files
Before running IntroBlocker, you need to fill the config file template (parameters.sh) and create parameter files (chr_list_file, taxa_bam_file, chr_vcf_file, taxa_order_file) according to [file format](https://github.com/wangzihell/IntroBlocker/wiki/File-format). 

### Step 3: Run IntroBlocker
```
bash ./pipeline.sh 
```
The major steps could also be conducted seprately.  

## Demo
A toy dataset has been included (Demo_data) which contains BAM files and VCF file for 5 taxa and 1 chromosome. By going through all the steps above, a pdf file should be generated in the 05-Mosaic-graph-visualization directory. 
