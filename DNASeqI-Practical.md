Log in to the ACF and go to your personal project folder in the class directory.

## Set Up and Get Data
Start a project directory (inside your home directory)
~~~
mkdir e_coli
cd e_coli
~~~

Load NCBI software
~~~
module load SRAToolkit
~~~

Download data
~~~
mkdir raw_data
cd raw_data
fastq-dump --split-files DRR021342
~~~

Get the reference genome as well, which will use to map the reads against
~~~
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.gff.gz
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_protein.faa.gz
~~~

## Interactive session and examining files

Use qsub to get an interactive session.

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1`

Check that you are on a compute node.

`uname -a`

Get back to your directory (e_coli/raw_data) and examine the files.

* Unzip the ones that end in .gz (the command is gunzip)
* Look at the number of lines
* Look at the (human readable) file size
* Try out head and tail
* For the sequence files, how do you figure out how many sequences are in each file?
  * For fasta, `grep -c '^>' <filename>`
  * For fastq, counting the number of lines and dividing by 4
 
If this were actual data you didn't want to lose, how would you remove write permissions? Give it a try and then try to delete the data.

## Quality Examination
We can use FASTQC to generate a report summarizing many quality statistics. First, lets keep our directory organized and set up a sensible structure.
~~~
cd ..
mkdir analysis
cd analysis
mkdir 1_fastqc
cd 1_fastqc
~~~

Load the software

~~~
module load fastqc
~~~

And run it

~~~
fastqc -t 2 -o . ../../raw_data/DRR021342_1.fastq
fastqc -t 2 -o . ../../raw_data/DRR021342_2.fastq
~~~

The -t flag specifies number of threads and the -o flag specifies where to put the output files.

Copy the fastqc results to your computer to check the quality with scp. Here's an example of an scp command, to be run from a terminal on your computer (not from the acf terminal).

~~~
scp username@datamover1.nics.utk.edu:/lustre/haven/courses/EPP622-2018Fa/username/e_coli/analysis/1_fastqc/*html .
~~~

Open these files and see what kind of quality we have. Looks like we have a few quality issues, especially with R2.

[More info about random hexamer priming not being so random](https://sequencing.qcfail.com/articles/positional-sequence-bias-in-random-primed-libraries/)

## Trimming

New dir. Keep it clean and organized.

~~~
cd ..
mkdir 2_trimmomatic
cd 2_trimmomatic
~~~

While the ACF system says it has Trimmomatic available as a module, I couldn't get it to work. So I put a copy for us to use in our class project directory. 

Now lets run trimmomatic for both adapter removal and quality:
~~~
java -jar /lustre/haven/courses/EPP622-2018Fa/software/Trimmomatic-0.38/trimmomatic-0.38.jar PE \
../../raw_data/DRR021342_1.fastq \
../../raw_data/DRR021342_2.fastq \
DRR021342_1.trimmed.paired.fastq \
DRR021342_1.trimmed.unpaired.fastq \
DRR021342_2.trimmed.paired.fastq \
DRR021342_2.trimmed.unpaired.fastq \
ILLUMINACLIP:/lustre/haven/courses/EPP622-2018Fa/software/Trimmomatic-0.38/adapters/TruSeq3-PE.fa:2:30:10 \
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

## Before and After

So what did Trimmomatic do? What are some ways you can tell?

* count the sequences before and after
* look at the file size before and after
* rerun fastqc and look at the detailed report