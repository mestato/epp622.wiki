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
You can also copy these three files from ````/lustre/projects/staton/teaching/epp622/mouse16s````

Now we can get an interactive session on newton with qrsh. Get back to data dir.
~~~
qrsh -l mem=6G
cd mouse16s/raw_data
unzip Silva.bacteria.zip
unzip Trainset9_032012.pds.zip
unzip MiSeqSOPData.zip
ls
cd MiSeq_SOP
ls
~~~
We have samples from Female 3 on days 0-9 and 141-150. (Excluding day 4)

For this dataset, the authors have provided a file named "stability.file" - you will need to generate this for your own data. Its tab-delimited format is library name, then name of read 1 file, then name of read2 file. For our example:
~~~
F3D0    F3D0_S188_L001_R1_001.fastq F3D0_S188_L001_R2_001.fastq
F3D141  F3D141_S207_L001_R1_001.fastq   F3D141_S207_L001_R2_001.fastq
F3D142  F3D142_S208_L001_R1_001.fastq   F3D142_S208_L001_R2_001.fastq
F3D143  F3D143_S209_L001_R1_001.fastq   F3D143_S209_L001_R2_001.fastq
F3D144  F3D144_S210_L001_R1_001.fastq   F3D144_S210_L001_R2_001.fastq
...
~~~

## Mothur software
~~~
cd ~/mouse16s/analysis
module load mothur
~~~

Now we can launch mothur
~~~
mothur
~~~

Lets tell mothur where out input files are and where we would like output files to go 
~~~
set.dir(input=~/mouse16s/raw_data/MiSeq_SOP, output=~/mouse16s/analysis)
~~~

We can also practice the system and help commands
~~~
system(ls)
help()
set.dir(help)
cluster(help)
get.current()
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

You'll notice we get a few errors before it completes. It looks for the file in the input directory (where the raw data is), but this file was created in the output directory. Next it tries the output directory and finds it, then completes the command successfully. We can fix this error by resetting the directories again:
~~~
set.dir(input=~/mouse16s/analysis, output=~/mouse16s/analysis)
~~~

And if we rerun the summary.seqs command, it works without an error.
~~~
summary.seqs(fasta=stability.trim.contigs.fasta)
~~~

## Continuing on 
The [rest of the MiSeq SOP](http://www.mothur.org/wiki/MiSeq_SOP) works pretty well, and its worth going through command by command to understand how the software works. (And once you have working protocol, you can embed it in a script and run all at once.)

Note that some of the commands (for example pcr.seqs) are different from the wiki commands. This is because we are being organized and keeping raw files separate from analysis files. So, for example for the pcr command, we need to specify that the silva database is in a different location. This is feasible for any command by either resetting the global directories (set.dir), which we've already seen OR for some, by specifying a new input directory for that command with the flag inputdir. This also changes the global "remembered" input file.

Here are commands that worked for me:
~~~
screen.seqs(fasta=stability.trim.contigs.fasta, group=stability.contigs.groups, maxambig=0, maxlength=275)

unique.seqs(fasta=stability.trim.contigs.good.fasta)

count.seqs(name=stability.trim.contigs.good.names, group=stability.contigs.good.groups)

## remember to specify dir to get silva db
pcr.seqs(fasta=silva.bacteria.fasta, start=11894, end=25319, keepdots=F, inputdir=~/mouse16s/raw_data/silva.bacteria)

## reset directory back to analysis dir
set.dir(input=~/mouse16s/analysis, output=~/mouse16s/analysis)

system(mv silva.bacteria.pcr.fasta silva.v4.fasta)

align.seqs(fasta=stability.trim.contigs.good.unique.fasta, reference=silva.v4.fasta)

summary.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table)

screen.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table, summary=stability.trim.contigs.good.unique.summary, start=1968, end=11550, maxhomop=8)

filter.seqs(fasta=stability.trim.contigs.good.unique.good.align, vertical=T, trump=.)

unique.seqs(fasta=stability.trim.contigs.good.unique.good.filter.fasta, count=stability.trim.contigs.good.good.count_table)

pre.cluster(fasta=stability.trim.contigs.good.unique.good.filter.unique.fasta, count=stability.trim.contigs.good.unique.good.filter.count_table, diffs=2)

chimera.uchime(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.count_table, dereplicate=t)

remove.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.fasta, accnos=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.accnos)

classify.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.count_table, reference=~/mouse16s/raw_data/trainset9_032012.pds.fasta, taxonomy=~/mouse16s/raw_data/trainset9_032012.pds.tax, cutoff=80)

chimera.uchime(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.count_table, dereplicate=t)

remove.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.fasta, accnos=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.accnos)

classify.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.count_table, reference=~/mouse16s/raw_data/trainset9_032012.pds.fasta, taxonomy=~/mouse16s/raw_data/trainset9_032012.pds.tax, cutoff=80)

remove.lineage(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.count_table, taxonomy=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pds.wang.taxonomy, taxon=Chloroplast-Mitochondria-unknown-Archaea-Eukaryota)

get.groups(count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.pick.count_table, fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.fasta, groups=Mock)

## skipping mock community analysis

remove.groups(count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.pick.count_table, fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.fasta, taxonomy=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pds.wang.pick.taxonomy, groups=Mock)

dist.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.fasta, cutoff=0.20)

cluster(column=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.dist, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.pick.pick.count_table)

cluster.split(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.pick.pick.count_table, taxonomy=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pds.wang.pick.pick.taxonomy, splitmethod=classify, taxlevel=4, cutoff=0.15)

make.shared(list=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.an.unique_list.list, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.pick.pick.count_table, label=0.03)

classify.otu(list=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.an.unique_list.list, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.pick.pick.pick.count_table, taxonomy=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pds.wang.pick.pick.taxonomy, label=0.03)

## Analysis
system(mv stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.an.unique_list.shared stability.an.shared)

system(mv stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pick.pick.an.unique_list.0.03.cons.taxonomy stability.an.cons.taxonomy)

count.groups(shared=stability.an.shared)

sub.sample(shared=stability.an.shared, size=2241)

## Alpha diversity
rarefaction.single(shared=stability.an.shared, calc=sobs, freq=100)

summary.single(shared=stability.an.shared, calc=nseqs-coverage-sobs-invsimpson, subsample=2441)

## Beta diversity
heatmap.bin(shared=stability.an.0.03.subsample.shared, scale=log2, numotu=50) 

dist.shared(shared=stability.an.shared, calc=thetayc-jclass, subsample=2241)

heatmap.sim(phylip=stability.an.thetayc.0.03.lt.ave.dist)
~~~

Image files from beta analysis:

[stability.an.0.03.subsample.0.03.heatmap.bin.svg](https://github.com/mestato/epp622/blob/master/stability.an.0.03.subsample.0.03.heatmap.bin.svg)

[stability.an.0.03.subsample.0.03.sharedsobs.F3D0-F3D1-F3D2-F3D3.svg](https://github.com/mestato/epp622/blob/master/stability.an.0.03.subsample.0.03.sharedsobs.F3D0-F3D1-F3D2-F3D3.svg)

[stability.an.jclass.0.03.lt.ave.heatmap.sim.svg](https://github.com/mestato/epp622/blob/master/stability.an.jclass.0.03.lt.ave.heatmap.sim.svg)

[stability.an.thetayc.0.03.lt.ave.heatmap.sim.svg](https://github.com/mestato/epp622/blob/master/stability.an.thetayc.0.03.lt.ave.heatmap.sim.svg)