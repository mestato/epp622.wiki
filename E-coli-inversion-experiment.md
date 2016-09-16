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

Open these files and see what kind of quality we have.