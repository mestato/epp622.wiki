## Data preparation (from *Arabidopsis thaliana*)

### Set up data directory

```
cd ~ 
mkdir RNASeq_lab_I
cd RNASeq_lab_I && mkdir raw_data
```

### Reference genome

```
cd ~/RNASeq_lab_I/raw_data
wget ftp://ftp.ensemblgenomes.org/pub/plants/release-28/fasta/arabidopsis_thaliana/dna/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa.gz
```
### Genome annotation

```
cd ~/RNASeq_lab_I/raw_data
wget ftp://ftp.ensemblgenomes.org/pub/release-28/plants/gtf/arabidopsis_thaliana/Arabidopsis_thaliana.TAIR10.28.gtf.gz
gunzip *gz ## uncompress all .gz files in your current directory
```

### Raw reads

  * RAN sequences from 4 phenotypes of A. thaliana under 4 different stress treatment. [https://www.ebi.ac.uk/ena/data/view/PRJDB2508](https://www.ebi.ac.uk/ena/data/view/PRJDB2508)
  * Phenotype and Stress Info: [https://github.com/mestato/epp622/blob/master/RNA_labs_data/experimental_info.csv](https://github.com/mestato/epp622/blob/master/RNA_labs_data/experimental_info.csv)

    ```
    cd ~/RNASeq_lab_I/raw_data
    ln -s /lustre/haven/courses/EPP622-2018Fa/nsoltan1/RNASeq_raw_data ## create a softlink from the directory containing all 16 raw reads
    ```

## Let's get an interactive session for our work

    qsub -I -A ACF-UTK0085 -q debug -l nodes=1

### Run STAR

```
module load star
cd ~/RNASeq_lab_I
mkdir analysis 
mkdir alignment_STAR && cd alignment_STAR
mkdir genomeDir
```

1. __Index reference genome__

    ```
    
    STAR --runMode genomeGenerate     \
        --genomeDir ./genomeDir       \
        --genomeFastaFiles ../../raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa  \
        --runThreadN 2      \
        --sjdbGTFfile ../../raw_data/Arabidopsis_thaliana.TAIR10.28.gtf   \
        --sjdbOverhang 101
    ```
    
    * `runMode genomeGenerate`: run genome indices generation job, default is to run alignment.
    * `--genomeDir`: specify the directory for storing genome indices
    * `--genomeFastaFiles`: one or more FASTA files with genome reference sequences
    * `--runThreadN`: the number of threads to use.
    * `sjdbGTFfile`: The annotation file that STAR uses to build splice junctions database
    * `sjdbOverhang`: specifies the length of genomic sequence around the annotated junction. Usually it is set to __*Readlength - 1*__.
    
    + Command line to get the read length
        
        * Read 1: 
        
           ```
           head -2 ../../raw_data/RNASeq_raw_data/DRR016140_1.fastq | awk "{print length}" | tail -2
           ```
           
        * Read 2: 
        
          ```
          head -2 ../../raw_data/RNASeq_raw_data/DRR016140_2.fastq | awk "{print length}" | tail -2
          ```

2. __Align the reads__

    * We have 16 pairs of reads file. We can use a for loop to get the job done, instead of running the command 16 times.
        
        ```
        cd ~/RNASeq_lab_I/analysis/alignment_STAR   ## make sure you are in the right directory
        mkdir alignment_output   ## create a directory to store the alignment output files
        ```

        ```
        for i in `all seq`
        do
             STAR --genomeDir ./genomeDir       \
                  --readFilesIn ../../raw_data/RNASeq_raw_data/DRR0161${i}_1.fastq ../../raw_data/RNASeq_raw_data/DRR0161${i}_2.fastq      \
                  --outFileNamePrefix ./alignment_output/DRR0161${i}_  \
                  --outSAMtype BAM SortedByCoordinate     \
                  --runThreadN 2
        done
        ```
        
        * `--genomeDir`: specifies the directory where you put your genome indices
        * `--readFilesIn`: your paired RNASeq reads files.
        * `--outFileNamePrefix`: your output file name prefix. 
        * `--outSAMtype`: your output file type. Here we want the generated bam file to be sorted by coordination.
        * `--runThreadN`: the number of threads to be used.

## Obtain alignment info.

  * This file `log.final.out` holds the actual alignment information for each read

       ```
       cat ${i}log.final.out
       ```

  * Check other alignment stat. from BAM files by `samtools flagstat` tool

    ```
    cd ~/RNASeq_lab_I/analysis/alignment_STAR
    mkdir flagstat_output

    for i in `all seq`
    do
    samtools flagstat ./alignment_output/DRR0161${i}_Aligned.sortedByCoord.out.bam > 
    ./flagstat_output/DRR0161${i}_flagstat.txt
    done
    ```
## Result description

```
cd ~/RNASeq_lab_I/analysis/alignment_STAR/flagstat_output

cat DRR016125_flagstat.txt
```
```
256344 + 0 in total (QC-passed reads + QC-failed reads)
16598 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
256344 + 0 mapped (100.00% : N/A)
239746 + 0 paired in sequencing
119873 + 0 read1
119873 + 0 read2
239746 + 0 properly paired (100.00% : N/A)
239746 + 0 with itself and mate mapped
0 + 0 singletons (0.00% : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```

* __QC-passed reads__: platform/aligner specific flag.
* __secondary__: the same read may have multiple alignments. One of these alignments is considered primary. Others are secondary.
* __supplementary__: parts of a reads mapped to different regions (chimeric alignment). One of these aligned regions is representative, others are supplementary.
* __duplicates__: PCR duplicates. Read the same sequence multiple times.
* __with itself and mate mapped__: both paired reads are mapped.
* __singletons__: one of the paired reads is mapped.


#### Important stats include: 

  + *__`properly paired`__*
  + *__`with itself and mate mapped`__*
  + *__`secondary`__*

## Use `.bam` file for alignment visualization

```
cd ~/RNASeq_lab_I/analysis/alignment_STAR/alignment_output

/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools index \
DRR016125_Aligned.sortedByCoord.out.bam
```
This creates an index file, which ends in `.bai` (**ba**m **i**ndex).

## Visualize with IGV

[IGV](https://www.broadinstitute.org/igv/) (Integrative Genomics Viewer), from the Broad Institute, is a high-performance visualization tool for interactive exploration of large, integrated genomic datasets.

It can read in different file formats, [details are available on this web page](https://www.broadinstitute.org/software/igv/RecommendedFileFormats)

In this case, we will use:

* the reference genome
* a special index file for the reference genome
  ```
  cd ~/RNASeq_lab_I/raw_data
  /lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
  faidx ~/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa
  ```
   This creates an index file ending in `.fa.fai`

* the annotations for the reference genome in gtf format
* the read alignment file, which must be a sorted BAM file
* an index file for the sorted BAM file

To transfer the files, you have the same two options as earlier, FileZilla or scp. Here are the file locations if you are using FileZilla (replace your `username` instead of $USER):

```
/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa
/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa.fai
/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.gtf
/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/analysis/alignment_STAR/alignment_output/DRR016125_Aligned.sortedByCoord.out.bam
/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/analysis/alignment_STAR/alignment_output/DRR016125_Aligned.sortedByCoord.out.bam
.bai
```

For secure copy, here are example commands to run on your terminal (after you have navigated to your Desktop or another location you would like the files to be):

```
scp yourusername@duo.tennessee.edu:/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa .
scp yourusername@duo.tennessee.edu:/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa.fai .
scp yourusername@duo.tennessee.edu:/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.gtf .
scp yourusername@duo.tennessee.edu:/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/analysis/alignment_STAR/alignment_output/DRR016125_Aligned.sortedByCoord.out.bam .
scp yourusername@duo.tennessee.edu:/lustre/haven/courses/EPP622-2018Fa/$USER/RNASeq_lab_I/analysis/alignment_STAR/alignment_output/DRR016125_Aligned.sortedByCoord.out.bam
.bai .
```

Now, we will visualize the mapping on IGV

[Download](https://software.broadinstitute.org/software/igv/download) and unzip IGV, then launch it.

Make sure that files we need to upload to IGV are in a same folder:

```
Arabidopsis_thaliana.TAIR10.28.dna.genome.fa
Arabidopsis_thaliana.TAIR10.28.dna.genome.fa.fai
Arabidopsis_thaliana.TAIR10.28.gtf
DRR016125_Aligned.sortedByCoord.out.bam
DRR016125_Aligned.sortedByCoord.out.bam.bai
```