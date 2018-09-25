# Visualize alignments with samtools

We'll be using the reference genome a lot in this lesson. Lets create a symbolic link. 

`ln -s ../../raw_data/GCF_000005845.2_ASM584v2_genomic.fna`

Index the newest bam file. (Indexing the bam file is needed for many types of software to operate on a bam file)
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
GCF_000005845.2_ASM584v2_genomic.fna
~~~

Some instructions:
* '?' for help 
* 'g' then '=10,000' to go to a particular region (this latter instruction only works if you have a single reference sequence).
* 'q' to quit

Try to find a real variant in the viewer. For example, type g, then
`=8690`

# Improving alignments with GATK

Continuing with [the HTSLIB mapping to variant workflow](http://www.htslib.org/workflow/#mapping_to_variant), now we'll start using GATK.

* [GATK](https://software.broadinstitute.org/gatk/)
* [GATK Quickstart](https://software.broadinstitute.org/gatk/documentation/quickstart.php)
* [GATK Best Practices](https://software.broadinstitute.org/gatk/best-practices/)

GATK has much better workflows for variant calling and you should use them! We just don't have enough lab time to get quite that detailed, but you should see enough of the process to be able to expand to the full recommended workflow if needed.

GATK is going to help improve our alignments, so lets add it to the analysis folder name. You should start from your class project directory:

`cd /lustre/haven/courses/EPP622-2018Fa/yourusername/e_coli_fixed/analysis/`

Rename the 3_bwa folder

~~~
mv 3_bwa 3_bwa_and_gatk
cd 3_bwa_and_gatk
~~~

Create an index file for the reference genome.

~~~
java \
-jar /lustre/haven/courses/EPP622-2018Fa/software/picard-2.18.14.jar \
CreateSequenceDictionary \
R=GCF_000005845.2_ASM584v2_genomic.fna \
O=GCF_000005845.2_ASM584v2_genomic.dict
~~~

In order to reduce the number of miscalls of INDELs in your data it is helpful to realign your raw gapped alignment with the Broad’s GATK Realigner.

~~~
java -Xmx2g \
-jar /lustre/haven/courses/EPP622-2018Fa/software/GenomeAnalysisTK-3.8-1-0-gf15c1c3ef/GenomeAnalysisTK.jar \
-T RealignerTargetCreator \
-R GCF_000005845.2_ASM584v2_genomic.fna \
-I DRR021342_BWA_alignments_fixmate_lanesorted.bam \
-o DRR021342.intervals
~~~

~~~
java -Xmx4g \
-jar /lustre/haven/courses/EPP622-2018Fa/software/GenomeAnalysisTK-3.8-1-0-gf15c1c3ef/GenomeAnalysisTK.jar \
-T IndelRealigner \
-R GCF_000005845.2_ASM584v2_genomic.fna \
-I DRR021342_BWA_alignments_fixmate_lanesorted.bam \
-targetIntervals DRR021342.intervals \
-o DRR021342_BWA_alignments_fixmate_lanesorted_realigned.bam
~~~

To fully follow the workflow, next you would want to do a number of additional steps:
* BQSR from the Broad’s GATK allows you to reduce the effects of analysis artefacts produced by your sequencing machines. 
* Marking PCR and optical duplicates. 
* realign indels AGAIN

We're going to skip those to save time, and move on. Finally lets re-index our new BAM using samtools:

~~~
/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
index \
DRR021342_BWA_alignments_fixmate_lanesorted_realigned.bam
~~~

# Call Variants
