## Index the reference genome
Hop on newton, get an interactive shell and index the reference with samtools:

~~~
cd e_coli/raw_data
module load samtools
samtools faidx GCF_000005845.2_ASM584v2_genomic.fna
~~~

Lets grab the annotation file as well
~~~
cp /lustre/projects/staton/teaching/epp622/GCF_000005845.2.genes.gff .
cp /lustre/projects/staton/teaching/epp622/GCF_000005845.2.repeats.gff .
~~~

## Transfer files

You'll need lots of files for this lesson, transferred to your local laptop. Its best to put them all in one place.
The reference genome, its index and its annotation:
~~~
~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna.fai 
~/e_coli/raw_data/GCF_000005845.2.genes.gff .
~/e_coli/raw_data/GCF_000005845.2.repeats.gff .
~~~

The bam alignment file and its index:
~~~
~/e_coli/analysis/4_bwa/DRR021342.bam
~/e_coli/analysis/4_bwa/DRR021342.bam.bai
~~~

The filtered vcf:
~~~
~/e_coli/analysis/5_samtools/DRR021342.flt.vcf
~~~

We can also get the annotation for the reference.

## Install IGV

* Visit the Broad's website and [download IGV](http://software.broadinstitute.org/software/igv/download)
* Unzip by double clicking.
* Launch the app by double clicking on it (IGV_2.3.82.app)

## Check out high impact variants such as 
mutS    b2733   AAC75775    

ppiA    b3363   AAC76388

rpoS    b2741   AAC75783