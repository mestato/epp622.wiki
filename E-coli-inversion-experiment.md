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
fastqc -t 2 DRR021342_1.fastq
fastqc -t 2 DRR021342_2.fastq
~~~

Copy fastqc to your computer to check the quality with either scp or FileZilla.
From a terminal on your computer (not newton!)
~~~
scp login.newton.utk.edu:~/e_coli/analysis/1_trimming/*html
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
-o skewerQ10 \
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
-o skewerQ10                     # output directory
--mean-quality 10                # the lowest mean quality value allowed before trimming
--end-quality 10                 # trim 3' end until specified or higher quality reached
-t 2                             # number of threads
../../raw_data/DRR021342_1.fastq # read 1 file
../../raw_data/DRR021342_2.fastq # read 2 file
~~~

Lets say we wanted to get rid of adapters too, we could do that as well (and should if you know adapters!!!)
~~~
curl -LO https://s3.amazonaws.com/gen711/TruSeq3-PE.fa
skewer -l 25 -m pe -o skewerQ2 --mean-quality 2 --end-quality 2 -t 2 ../../raw_data/DRR021342_1.fastq ../../raw_data/DRR021342_2.fastq
skewer -l 25 -m pe -o skewerQ2 --mean-quality 2 --end-quality 2 -t 16 \
-x TruSeq3-PE.fa \
$HOME/reads/root_S13.R1.fq $HOME/reads/root_S13.R2.fq

#and

skewer -l 25 -m pe -o skewerQ30 --mean-quality 30 --end-quality 30 -t 16 \
-x TruSeq3-PE.fa \
$HOME/reads/root_S13.R1.fq $HOME/reads/root_S13.R2.fq