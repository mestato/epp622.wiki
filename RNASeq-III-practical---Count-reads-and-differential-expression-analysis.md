## Get sorted bam files

Option 1: Use your own sorted bam files from last lab (from STAR mapping). 

Option 2: Create soft-links from the folder of sorted bam files to your home directory.

```
cd ~
mkdir htseq && cd htseq
ln -s /lustre/haven/courses/EPP622-2018Fa/nsoltan1/RNASeq_II/analysis/alignment_bam_output
```

## Count reads using htseq

Get an interactive session first:

```
qsub -I -A ACF-UTK0085 -q debug -l nodes=1
```

### Write a script to automatically extract counts from all sorted bam files

```
nano count_reads.sh
```
```
for f in alignment_bam_output/*.bam

do

 names=$(echo $f | grep -o "DRR0161[0-9]*") 
 echo "The target bam file is: "$names
 echo "==================================================="
 filename=$(basename $f)
 base=${filename%%.bam*}
 /lustre/haven/courses/EPP622-2018Fa/software/htseq-0.9.1/bin/htseq-count --format=bam --order=pos --stranded=no \
 --type=gene --idattr=gene_id $f\
 Arabidopsis_thaliana.TAIR10.28.gtf \
 > $base.counts.txt 2> $base.out

 echo "The count data has been done for "$names
 echo "==================================================="

done

```

Change the file mode to make it executable, then run the command

```
chmod u+x count_reads.sh
./count_reads.sh
```

Since, for each bam file a range of 30-60 min is required to process the count reads, copy the results I obtained a few days ago to your local computer.

```
scp -r yourusername@duo.tennessee.edu:/lustre/haven/courses/EPP622-2018Fa/nsoltan1/RNASeq_lab_II/analysis/htseq_read_counts .
```

## Differential gene expression through R envionment

### Install DESeq2 and other required packages

```
## try http:// if https:// URLs are not supported
source("https://bioconductor.org/biocLite.R")
biocLite("DESeq2")
install.packages("colorspace")
install.packages("grid")
library("colorspace")
library("grid")
library("DESeq2")
```

### Load data into R

```
# Change working directory to the folder of read counts
setwd ("~/Desktop/htseq_read_counts")     

# Get file names
fileName <- list.files(path = ".", pattern = "*.txt")

# Get sample names
sampleName <- sapply(strsplit(fileName, "[.]"), "[", 1)

# Treatment
treatment <- factor(c("control","ABA","saline","dehydration","control","ABA","saline","dehydration","control","ABA","saline","dehydration","control","ABA","saline","dehydration"))

# Phenotype
phenotype <- factor(c("wildtype","wildtype","wildtype","wildtype","ros1-3","ros1-3","ros1-3","ros1-3","dml2-3","dml2-3","dml2-3","dml2-3","ros1dml2-3","ros1dml2-3","ros1dml2-3","ros1dml2-3"))
