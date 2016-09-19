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