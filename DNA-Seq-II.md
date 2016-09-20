At the end of the last class period, we finished trimming the read files. 

_**If you weren't here on Monday or you aren't sure your files are correctly trimmed, here are [[Lesson10CatchUp|instructions to get the materials]]. This is a clean copy of the directory from the end of Monday's class.**_

Now we need to recheck the quality to see if the trimming was appropriate and removed any major problems.

## Trimmomatic (again)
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


## Samtools (Visualizing the alignments)
[Samtools manual](http://www.htslib.org/doc/samtools.html) is a great place to start learning about this software.

~~~
module load samtools
~~~

Convert to sorted bam, then index
~~~
samtools sort -@ 2 -o DRR021342.bam DRR021342.sam
samtools index DRR021342.bam  
~~~

To view, we need to index the reference as well
~~~
samtools faidx GCF_000005845.2_ASM584v2_genomic.fna
~~~

Now we can try out the samtools viewer to see the mappings
~~~
samtools tview DRR021342.bam GCF_000005845.2_ASM584v2_genomic.fna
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

You first need to call samtools to produce the mpileup format, then pipe that to bcftools to do the actual variant calling. 
~~~
ln -s ../4_bwa/DRR021342.bam
ln -s ../4_bwa/GCF_000005845.2_ASM584v2_genomic.fna
samtools mpileup \
-uf GCF_000005845.2_ASM584v2_genomic.fna DRR021342.bam \
| \
bcftools call -mv > DRR021342.raw.vcf
~~~

There could still be low quality SNPs in this file, lets do some basic filtering
~~~
bcftools filter -s LowQual -e '%QUAL<20 || DP>100' DRR021342.raw.vcf > DRR021342.flt.vcf
~~~

## Intregrative Genomics Viewer

## SNPEff
~~~
mkdir 6_snpEff
~~~