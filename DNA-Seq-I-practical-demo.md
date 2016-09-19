Log in to newton, but stay on the head node for now.

## New download commands
~~~
cp /lustre/projects/staton/teaching/epp622/DRR021342_1.fastq .
cp /lustre/projects/staton/teaching/epp622/DRR021342_2.fastq .
cp /lustre/projects/staton/teaching/epp622/GCF_000005845.2_ASM584v2_genomic.fna .
~~~

## Set Up
Start a project directory (inside your home directory)
~~~
mkdir e_coli
cd e_coli
~~~

Get software
~~~
module load sra-tools trimmomatic bwa fastqc
~~~

Download data
~~~
mkdir raw_data
cd raw_data
fastq-dump --split-files DRR021342
~~~

Get the reference genome as well, which will use to map the reads against
~~~
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
gunzip GCF_000005845.2_ASM584v2_genomic.fna.gz
~~~


Lets examine the files.
~~~
wc -l DRR021342_1.fastq
wc -l DRR021342_2.fastq
head DRR021342_1.fastq
tail DRR021342_1.fastq
~~~

## Get an interactive session
Lets request 2 cores and 3Gb of RAM for each to speed things along
~~~
qrsh -pe threads 2 -l mem=4G
~~~

## Quality Examination
We can use FASTQC to generate a report summarizing many quality statistics.
~~~
cd e_coli
mkdir analysis
cd analysis
mkdir 1_fastqc
cd 1_fastqc
fastqc -t 2 -o . ../../raw_data/DRR021342_1.fastq
fastqc -t 2 -o . ../../raw_data/DRR021342_2.fastq
~~~

The -t flag specifies number of threads and the -o flag specifies where to put the output files.

Copy the fastqc results to your computer to check the quality with either scp or FileZilla. Here's an example of an scp command, to be run from a terminal on your computer (not from newton!)
~~~
scp login.newton.utk.edu:~/e_coli/analysis/1_fastqc/*html .
~~~

Open these files and see what kind of quality we have. Looks like we have a few quality issues, especially with R2.

##Trimming

New dir. Keep it clean and organized.

~~~
cd ..
mkdir 2_trimmomatic
cd 2_trimmomatic
~~~

Now lets run trimmomatic with a reasonable quality cut off of 10:
~~~
trimmomatic PE \
../../raw_data/DRR021342_1.fastq \
../../raw_data/DRR021342_2.fastq \
DRR021342_1.trimmed.paired.fastq \
DRR021342_1.trimmed.unpaired.fastq \
DRR021342_2.trimmed.paired.fastq \
DRR021342_2.trimmed.unpaired.fastq \
ILLUMINACLIP:/data/apps/trimmomatic/0.36/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
~~~

Lets break that command down:
~~~
trimmomatic PE                     # Paired end mode
../raw_data/DRR021342_1.fastq      # first read
../raw_data/DRR021342_2.fastq      # second read
DRR021342_1.trimmed.paired.fastq   # output - first reads, part of pair, trimmed
DRR021342_1.trimmed.unpaired.fastq # output - first reads, not paired, trimmed
DRR021342_2.trimmed.paired.fastq   # output - second reads, part of pair, trimmed
DRR021342_2.trimmed.unpaired.fastq # output - second reads, not paired, trimmed
ILLUMINACLIP:/data/apps/trimmomatic/0.36/adapters/TruSeq3-PE.fa:2:30:10 # adapter file
LEADING:3                          # trim bases at the end of the read if they are less than quality value of 3
TRAILING:3                         # trim bases at the beginning of the read if they are less than quality value of 3
SLIDINGWINDOW:4:15                 # trim bases if the average quality over a 4 base window is less than 15
MINLEN:36                          # discard reads if they are less than 36 bases
~~~


## Check quality again
Another new directory.
~~~
cd ..
mkdir 3_fastqc
cd 3_fastqc
~~~

Now we run fastqc again, but specify the trimmed files instead of the raw files.
~~~
fastqc -t 2 -o . ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
fastqc -t 2 -o . ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
~~~

And once it completes, transfer files to your computer to view again.
~~~
scp login.newton.utk.edu:~/e_coli/analysis/3_fastqc/*html .
~~~


## Mapping
Lets make a mapping directory
~~~
mkdir 4_bwa
cd 4_bwa
~~~


To use bwa to map the reads, we first need to index the genome. 
~~~
bwa index ~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
ls ~/e_coli/raw_data/
~~~
After the `ls` command you should see some new files that are named like the reference, but with new suffixes.

Now we can do the alignment. 
~~~
bwa mem \
-t 2 \
~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna \
../2_trimmomatic/DRR021342_1.trimmed.paired.fastq \
../2_trimmomatic/DRR021342_2.trimmed.paired.fastq \
> DRR021342.sam
~~~

Check out the sam file with head and tail.
