Start by logging into newton and getting an interactive session with 2 cores and 4Gb of RAM for each core.
~~~
qrsh -pe threads 2 -l mem=4G
~~~

At the end of the last class period, we finished trimming the read files. 

_**If you weren't here on Monday or you aren't sure your files are correctly trimmed, here are [[instructions to get the materials|Lesson10CatchUp]]. This is a clean copy of the directory from the end of Monday's class.**_

Now we need to recheck the quality to see if the trimming was appropriate and removed any major problems.

## Trimmomatic (again)
Lets create another new directory to hold our new fastqc output files.
~~~
cd e_coli/analysis
mkdir 3_fastqc
cd 3_fastqc
~~~

Load the software
~~~
module load fastqc
~~~

Now we run fastqc again, but specify the trimmed files instead of the raw files. The -t flag specifies the number of threads, the -o file is where to put the output files (in this case, in the current directory)
~~~
fastqc -t 2 -o . ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
fastqc -t 2 -o . ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
~~~

And once it completes, transfer files to your computer to view again.
~~~
scp username@login.newton.utk.edu:~/e_coli/analysis/3_fastqc/*html .
~~~


## Mapping
Now that we are satisfied with the trimming, its time to map the reads to the reference genome. Lets make a mapping directory
~~~
cd ..
mkdir 4_bwa
cd 4_bwa
~~~

Load the software
~~~
module load bwa
~~~


To use bwa to map the reads, we first need to index the genome. 
~~~
bwa index ~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
ls ~/e_coli/raw_data/
~~~

After the `ls` command you should see some new files that are named like the reference, but with new suffixes.

Now we can do the alignment. (This will take 5-10 minutes)
~~~
bwa mem \
-t 2 \
~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna \
../2_trimmomatic/DRR021342_1.trimmed.paired.fastq \
../2_trimmomatic/DRR021342_2.trimmed.paired.fastq \
> DRR021342.sam
~~~
The only flag is the -t, which specifies the number of threads to use. [Check out the bwa home page for more info on other flags](http://bio-bwa.sourceforge.net/)

If you list the files in the directory, you should now see a sam file - use head and tail to examine the file and see if it really looks like a sam file.


## Samtools (Visualizing the alignments)
[Samtools manual](http://www.htslib.org/doc/samtools.html) is a great place to start learning about this software.

~~~
module load samtools
~~~

Convert to sorted bam (this will take a little while), then index the bam file.
~~~
samtools sort -@ 2 -o DRR021342.bam DRR021342.sam
samtools index DRR021342.bam  
~~~

The -@ flag specifies the number of threads and the -o flag is used to specify the name of the output file.

To view, we need to index the reference as well. We'll create a symbolic link to the reference genome, for convenience. Its basically a file holder (not a real file) that **points to ** the real file. You can see where it points with `ls -l`
~~~
ln -s ~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
ls -l
~~~

Now to index
~~~
samtools faidx GCF_000005845.2_ASM584v2_genomic.fna
~~~

Now we can try out the samtools viewer to see the mappings
~~~
samtools tview DRR021342.bam GCF_000005845.2_ASM584v2_genomic.fna
~~~

Here some navigation information for the tview interface:
To work, this requires that both the reference fasta file and the mapping file are indexed.

To see a help menu, type
~~~
?
~~~
To get out of the help menu, type
~~~
q
~~~
To get out of the software entirely, type
~~~
Ctrl-C
~~~
To go to a particular place, type
~~~
g
~~~
And in the box that appears, type
~~~
=753200
~~~

## Samtools (Calling Variants)
This is going to produce a whole slew of new files, so lets create a new directory
~~~
cd ..
mkdir 5_samtools
cd 5_samtools
~~~

Get the software
~~~
module load bcftools
~~~

You first need to call samtools to produce the mpileup format, then pipe that to bcftools to do the actual variant calling. First, we'll create some more symbolic links to make the command easier to understand/type.
~~~
ln -s ../4_bwa/DRR021342.bam
ln -s ~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
~~~

If you were feeling patient, you **could** run the following command from the prompt (but it takes 20-30 minutes to run):
~~~
samtools mpileup \
-uf GCF_000005845.2_ASM584v2_genomic.fna DRR021342.bam \
| \
bcftools call -mv --threads 2 > DRR021342HM.raw.vcf
~~~

**Instead**, we can also submit a job to newton, then log out and come back later.  Here is the job file:
~~~
#$ -N samtools
#$ -cwd
#$ -S /bin/bash
#$ -q short*
#$ -l mem=3G

module load samtools
module load bcftools

samtools mpileup \
-uf GCF_000005845.2_ASM584v2_genomic.fna DRR021342.bam \
| \
bcftools call -mv > DRR021342.raw.vcf
~~~
This a standard command for calling variants - we create an mpileup file with samtools and immediately pipe it to bcftools for variant identification.

There could still be low quality variants in this file, lets do some basic filtering
~~~
bcftools filter -s LowQual -e '%QUAL<20 || DP>100' DRR021342.raw.vcf > DRR021342.flt.vcf
~~~

## SNPEff

We have to manually install the software in our home directories - its installed on newton, but we can't add a new reference genome due to permission issues. These install instructions are taken from [these SnpEff installation directions](http://snpeff.sourceforge.net/download.html)
~~~
cd ~
mkdir software
cd software
wget http://sourceforge.net/projects/snpeff/files/snpEff_latest_core.zip
unzip snpEff_latest_core.zip
~~~

~~~
cd ~/e_coli/analysis
mkdir 6_snpEff
cd 6_snpEff
~~~

To find a database (over 20,000 represented)
~~~
java -jar /data/apps/snpeff/4.2/snpEff.jar databases | grep -i Escherichia_coli
~~~
This produces a lot files - a lot of E coli strains have been sequenced. Lets search by our particular reference
~~~
java -jar /data/apps/snpeff/4.2/snpEff.jar databases | grep -i  GCA_000005845
~~~


Fix genome sequence name
~~~
sed 's/NC_000913.3/Chromosome/' DRR021342.flt.vcf  > DRR021342.flt.renamed.vcf
~~~

Lets run snpEff with our genome and filtered vcf file. This will output a new vcf file with the functional annotations.
~~~
java -Xmx4g -jar ~/software/snpEff/snpEff.jar GCA_000005845.2.29 ../5_samtools/DRR021342.flt.vcf > DRR021342.flt.ann.vcf
~~~

Extensive [SnpEff documentation](http://snpeff.sourceforge.net/SnpEff_manual.html#trouble)