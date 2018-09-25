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

# Call Variants
