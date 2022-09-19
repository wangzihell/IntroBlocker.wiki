* chr_list.txt  
This file contains the names of chromosomes to proceed. The format is as follows.
```
chr1A
chr1B
chr2A
chr2B
```

* chr_vcf.txt  
This file contains the absolte path of VCF files for each chromosomes. The format is as follows.
```
chr	path
chr1A	/data2/rawdata2/demo/vcf/chr1A.vcf.gz
chr1B	/data2/rawdata2/demo/vcf/chr1B.vcf.gz
chr2A	/data2/rawdata2/demo/vcf/chr2A.vcf.gz
chr2B	/data2/rawdata2/demo/vcf/chr2B.vcf.gz
```

* taxa_bam.txt  
This file contains the absolte path of BAM files for each taxas and chromosomes. The format is as follows.
```
taxa	chr	path
S1	chr1A	/data2/rawdata2/demo/bam/S1.dedup.bam
S1	chr1B	/data2/rawdata2/demo/bam/S1.dedup.bam
S1	chr2A	/data2/rawdata2/demo/bam/S1.dedup.bam
S1	chr2B	/data2/rawdata2/demo/bam/S1.dedup.bam
S2	chr1A	/data2/rawdata2/demo/bam/S2.dedup.bam
S2	chr1B	/data2/rawdata2/demo/bam/S2.dedup.bam
S2	chr2A	/data2/rawdata2/demo/bam/S2.dedup.bam
S2	chr2B	/data2/rawdata2/demo/bam/S2.dedup.bam
S3	chr1A	/data2/rawdata2/demo/bam/S3.dedup.bam
S3	chr1B	/data2/rawdata2/demo/bam/S3.dedup.bam
S3	chr2A	/data2/rawdata2/demo/bam/S3.dedup.bam
S3	chr2B	/data2/rawdata2/demo/bam/S3.dedup.bam
```

* taxa_order.txt  
This file contains the group of each taxa. Taxas of same group should be put successively. The priority of groups is defined by the order of groups appears in this file.
```
taxa	group
S1	WildEmmer
S2	HexaploidWheat
S3	HexaploidWheat
```
