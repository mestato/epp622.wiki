## Set Up
Start a project directory (inside your home directory)
~~~
mkdir e_coli
cd e_coli
~~~

Get software
~~~
module load sra-tools skewer bwa fastqc
~~~


Download data
~~~
mkdir raw_data
cd raw_data
fastq-dump --split-files DRR021342
~~~

## Quality and Stats
Do some stats on the command line


Time for quality control. FASTQC
~~~
cd ..
mkdir analysis
cd analysis
mkdir 1_fastqc
cd 1_fastqc
fastqc -t 2 -o . DRR021342_1.fastq
fastqc -t 2 -o . DRR021342_2.fastq
~~~

The -t flag specifies number of threads and the -o flag specifies where to put the output files.


Copy the fastqc results to your computer to check the quality with either scp or FileZilla.
From a terminal on your computer (not newton!)
~~~
scp login.newton.utk.edu:~/e_coli/analysis/1_fastqc/*html .
~~~

Open these files and see what kind of quality we have. Looks like we have a few quality issues, especially with R2.

##Trimming

New dir. Keep it clean and organized.

~~~
cd ..
mkdir 2_skewer
cd 2_skewer
~~~

Now lets run skewer with a reasonable quality cut off of 10:
~~~
skewer \
-l 25 \
-m pe \
-o DRR021342 \
--mean-quality 10 \
--end-quality 10 \
-t 2 \
../../raw_data/DRR021342_1.fastq \
../../raw_data/DRR021342_2.fastq
~~~

Lets break that command down:
~~~
skewer                           # program name
-l 25                            # minimum read length allowed after trimming. 
-m pe                            # trimming mode, in this case paired ends
-o DRR021342                     # output directory
--mean-quality 10                # the lowest mean quality value allowed before trimming
--end-quality 10                 # trim 3' end until specified or higher quality reached
-t 2                             # number of threads
../../raw_data/DRR021342_1.fastq # read 1 file
../../raw_data/DRR021342_2.fastq # read 2 file
~~~

This uses the default TruSeq Illumina Universal adapter for trimming. Lets say we wanted to specify a different adapter (and you should always check on adapter seqs!!!). First, download the new adapter file or create it by pasting in the sequences from the library manual.
~~~
curl -LO https://s3.amazonaws.com/gen711/TruSeq3-PE.fa
~~~

Now run skewer with the additional -x flag to specify fasta file of adapters:
~~~
skewer \
-l 25 \
-m pe \
-o DRR021342 \
--mean-quality 10 \
--end-quality 10 \
-t 2 \
-x TruSeq3-PE.fa \
../../raw_data/DRR021342_1.fastq \
../../raw_data/DRR021342_2.fastq
~~~

Now normally, you would go check the quality with fastqc again. But I've already done that, and I know that skewer hasnt' fixed the first base in read 2. So lets fix that next.
~~~
skewer -m head -o DRR021342-trimmed-pair2 --end-quality 10 --mean-quality 10 -t 2 DRR021342-trimmed-pair2.fastq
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
fastqc -t 2 -o . ../2_skewer/DRR021342-trimmed-pair1.fastq
fastqc -t 2 -o . ../2_skewer/DRR021342-trimmed-pair2.fastq
~~~

And once it completes, transfer files to your computer to view again.
~~~
scp login.newton.utk.edu:~/e_coli/analysis/3_fastqc/*html .
~~~