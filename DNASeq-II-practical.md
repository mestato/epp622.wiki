## Fixing Read Problem

After class was over I realized the fastq-dump gets misformatted files for this particular read set (it became obvious during read mapping, when BWA couldn't identify proper pairs). Instead of redoing the last lesson, I already redid it and you should copy the folder  e_coli_fixed.

First change to your home directory in the class project directory

~~~
cd /lustre/haven/courses/EPP622-2018Fa/username
~~~

Next copy the new folder

~~~
cp -r /lustre/haven/courses/EPP622-2018Fa/mstaton1/e_coli_fixed .
~~~


## Examine FASTQC files

You should have fastqc files on your laptop to examine via a web browser, but unfortunately those were for the misformatted files. Here are links to the files that come from the correctly formatted reads. Open these files and see what kind of quality we have.

* [DRR021342_1_fastqc.html](http://htmlpreview.github.com/?https://github.com/mestato/epp622/blob/master/2018/DRR021342_1_fastqc.html)
* [DRR021342_2_fastqc.html](http://htmlpreview.github.com/?https://github.com/mestato/epp622/blob/master/2018/DRR021342_2_fastqc.html)

You can recopy them to your laptop from the new e_coli_fixed directory if you want to try scp again.

More information about FastQC:
* [FASTQC Homepage](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [Interpreting FASTQC results](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/)
* [More info about random hexamer priming not being so random](https://sequencing.qcfail.com/articles/positional-sequence-bias-in-random-primed-libraries/)

## Trimming
Qsub to the Debug Queue if your last name begins with A-N:

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1`

Qsub to the Debug Queue if your last name begins with O-Z:

`qsub -I -A ACF-UTK0011 -q debug -l walltime=1:00:00,nodes=1`

Check that you are on a compute node.

`uname -a`

Go to your personal project folder in the class directory. You should have an e_coli folder with the following structure.

![](https://github.com/mestato/epp622/blob/master/2018/Lesson9-%20filesystem.jpg)

## Trimming

New dir. Keep it clean and organized. **Start from the analysis folder.**

~~~
mkdir 2_trimmomatic
cd 2_trimmomatic
~~~

Software links:
* [Trimmmomatic](http://www.usadellab.org/cms/?page=trimmomatic)
* [Manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

While the ACF system says it has Trimmomatic available as a module, I couldn't get it to work. So I put a copy for us to use in our class project directory. We'll need to use the full path to call this program.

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
* rerun fastQC and look at the detailed report (this is your homework!)

## Mapping

From mapping all the way through variant calling, we are going to follow [this recommended workflow from htslib](http://www.htslib.org/workflow/#mapping_to_variant).

Create the 3_bwa directory under analysis and change into it.

Software: [BWA](http://bio-bwa.sourceforge.net/)

This is available on the ACF (although a few versions back from the most recent).

~~~
module load bwa
~~~

Build the index
~~~
bwa index ../../raw_data/GCF_000005845.2_ASM584v2_genomic.fna 
~~~

Do the mapping

~~~
bwa mem -R '@RG\tID:DRR021342\tSM:SAMD00018479\tLB:library1' \
-t 2 \
../../raw_data/GCF_000005845.2_ASM584v2_genomic.fna \
../../raw_data/DRR021342_1.fastq \
../../raw_data/DRR021342_2.fastq \
> DRR021342_BWA_alignments.sam 
~~~

Use head and tail to examine the sam file and see if it looks like we expect.


Now that we have a sam file, we'll want to start using the software package samtools, which has tons of great functions. I installed the latest version in our class folder, so we'll need to use full paths.

[Samtools Documentation](http://www.htslib.org/doc/samtools.html)

Get some mapping statistics

~~~
/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
stats \
DRR021342_BWA_alignments.sam \
> DRR021342_BWA_alignments.stats
~~~

Clean up read pairing information and flags as recommended by the workflow. (This also goes ahead and converts to bam).

~~~
/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
fixmate \
-O bam \
DRR021342_BWA_alignments.sam \
DRR021342_BWA_alignments_fixmate.bam
~~~

To sort them from name order into coordinate order:

~~~
/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
sort \
-O bam \
-o DRR021342_BWA_alignments_fixmate_lanesorted.bam \
-T /tmp/DRR021342 \
DRR021342_BWA_alignments_fixmate.bam
~~~

# Visualize alignments with samtools

Index the final bam file. (Indexing the bam file is needed for many types of software to operate on a bam file)
~~~
/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
index \
DRR021342_BWA_alignments_fixmate_lanesorted.bam
~~~

And launch the visualization:
~~~
/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
tview \
DRR021342_BWA_alignments_fixmate_lanesorted.bam \
../../raw_data/GCF_000005845.2_ASM584v2_genomic.fna
~~~

In the viewer, press '?' for help and press 'g' to check the alignment start from a region in the format like '=10,000,000' (this latter instruction only works if you have a single reference sequence).

Try to find a real variant in the viewer. For example, type g, then
`=8690`