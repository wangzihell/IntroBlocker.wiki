The output of IntroBlocker includes two parts: 1) the mosaic graphs of AHGs and 2) text files 

### 1) the mosaic graphs of AHGs
The typical figure of mosaic graphs of AHGs is annotated as follow:  
![](https://github.com/wangzihell/IntroBlocker/wiki/chr2A.png)

### 2) the text files of AHG-related information
The suffix of the file containing AHG information is (.grp).
```
CHROM  start     end       GH134  GH174  GT442  GT443  GH441  CDC_Landmark  CRR072256
chr2A  0         5000000   -4     -4     1      3      -4     -4            2
chr2A  5000000   10000000  -6     -6     1      -3     -8     -8            -2
chr2A  10000000  15000000  -6     -6     0      0      0      -6            0
chr2A  15000000  20000000  -6     -6     0      0      0      -6            0
chr2A  20000000  25000000  -3     -3     -1     -3     -3     -3            2
chr2A  25000000  30000000  -6     -6     1      -3     -6     -6            2
chr2A  30000000  35000000  -6     -6     1      -3     -6     -6            2
chr2A  35000000  40000000  -4     -4     1      3      -4     -4            2
chr2A  40000000  45000000  9      -6     1      -2     8      -6            -2
```
In this file, each line represents a bin, the first three columns indicate the position of this bin and the remaning columns indicate the AHG of each accession. For each accession, 0 indicates CNV bin and numbers another than 0 indicate different AHG types. Specially, position number indicates unique AHG type in this bin.
