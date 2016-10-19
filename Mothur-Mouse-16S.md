##16S amplicon data processing

We'll be using [MOTHUR](http://www.mothur.org/) and following [their standard protocol for MiSeq data](http://www.mothur.org/wiki/MiSeq_SOP).

### Set up
Log into head node and start a project directory with our standard structure.
~~~
mkdir mouse16s
cd mouse16s
mkdir raw_data
mkdir analysis
cd raw_data
~~~

Get the tutorial data. This includes the MiSeq runs, a SILVA database of 16S sequences and a mothur-formatted version of the RDP training set. 
~~~
wget http://www.mothur.org/w/images/d/d6/MiSeqSOPData.zip
wget http://www.mothur.org/w/images/9/98/Silva.bacteria.zip
wget http://www.mothur.org/w/images/5/59/Trainset9_032012.pds.zip
~~~

Now we can get an interactive session on newton with qrsh. Get back to data dir.
~~~
qrsh
cd mouse16s/raw_data
unzip Silva.bacteria.zip
unzip Trainset9_032012.pds.zip
unzip MiSeqSOPData.zip
ls
cd MiSeq_SOP
ls
~~~
We have samples from Female 3 on days 0-9 and 141-150. (Excluding day 4)

## Mothur software
~~~
cd ../analysis
module load mothur
~~~

For this dataset, the authors have provided a file named "stability.file" - you will need to generate this for your own data. Its tab-delimited format is library name, then name of read 1 file, then name of read2 file. For our example:
~~~
F3D0    F3D0_S188_L001_R1_001.fastq F3D0_S188_L001_R2_001.fastq
F3D141  F3D141_S207_L001_R1_001.fastq   F3D141_S207_L001_R2_001.fastq
F3D142  F3D142_S208_L001_R1_001.fastq   F3D142_S208_L001_R2_001.fastq
F3D143  F3D143_S209_L001_R1_001.fastq   F3D143_S209_L001_R2_001.fastq
F3D144  F3D144_S210_L001_R1_001.fastq   F3D144_S210_L001_R2_001.fastq
...
~~~

However, we want to keep our analysis in a different directory than the raw_data directory, so lets copy that file and alter it to have the full paths to our raw data.

~~~
cp ../raw_data/MiSeq_SOP/stability.files .
head stability.files
sed -i 's#\sF#\t~/mouse16s/raw_data/MiSeq_SOP#g' stability.files
head stability.files
~~~

Now we can launch mothur
~~~
mothur
~~~

Lets tell mothur where out input files are and where we would like output files to go 
~~~
set.dir(input=~/mouse16s/raw_data/MiSeq_SOP, output=~/mouse16s/analysis)
~~~

## Reducing sequencing and PCR errors
Combine reads across samples
~~~
make.contigs(file=stability.files, processors=1)
~~~

Get some summary information
~~~
summary.seqs(fasta=stability.trim.contigs.fasta)
~~~

More commands...
~~~
screen.seqs(fasta=stability.trim.contigs.fasta, group=stability.contigs.groups, maxambig=0, maxlength=275)
~~~

Mothur is keeping track of your current session. Find out what it currently knows about this session:
~~~
get.current()
~~~

More commands...
~~~
unique.seqs(fasta=stability.trim.contigs.good.fasta)
count.seqs(name=stability.trim.contigs.good.names, group=stability.contigs.good.groups)
summary.seqs(count=stability.trim.contigs.good.count_table)
pcr.seqs(fasta=silva.bacteria.fasta, start=11894, end=25319, keepdots=F, processors=8, inputdir=~/mouse16s/raw_data/silva.bacteria)
system(mv silva.bacteria.pcr.fasta silva.v4.fasta)
summary.seqs(fasta=silva.v4.fasta)
align.seqs(fasta=stability.trim.contigs.good.unique.fasta, reference=silva.v4.fasta)
summary.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table)
screen.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table, summary=stability.trim.contigs.good.unique.summary, start=1968, end=11550, maxhomop=8)
summary.seqs(fasta=current, count=current)
filter.seqs(fasta=stability.trim.contigs.good.unique.good.align, vertical=T, trump=.)
unique.seqs(fasta=stability.trim.contigs.good.unique.good.filter.fasta, count=stability.trim.contigs.good.good.count_table)