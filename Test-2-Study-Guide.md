## Lesson 10 Variant Calling

* What are two major impediments to calling variant data correctly?
* What is indel realignment?
* What is a genotype likelihood and what types of information are taken into account when calculating a genotype likelihood?
* What types of filtering would you want to do to select high quality variants?
* What is imputation?
* What is mpileup format?
* What are bcf and vcf formats? What types of data are stored?

## Lesson 11 Assembly

* What is a scaffold? (Specfically in terms of making contigs into scaffolds during assembly). What are types of data that can be used to make scaffolds?
* What makes assembly difficult? Biological reasons (the nature of genomes) and technology reasons ( problems arising from lab and sequencing techniques).
* Why are repeats particularly problematic for assembly?
* What is a de bruijn graph? What is a kmer? Given a single read and a kmer length, represent it as a (kmer) graph.
* What are some of the graph complexities that must be solved during a de bruijn graph assembly? (ie spur, bubble, frayed rope) and what causes them?
* What are the trade offs between small and large kmer values for assemblies?
* What are 3 metrics used to assess genome quality? Give an example of how you would address each. 
* What is an N50? Calculate an N50 score from a list of numbers.

## Lesson 12 ACF

* What is the command to submit a job? To check its status?
* What are the three required items at the top of a script that you can submit to the ACF queue? What are some other things you can specify at the top of the script? 
* What is the prefix you use on a line at the top of the script to signal that the scheduling software should use that line to understand the requirements for the script?
* What does the line 'cd $PBS_O_WORKDIR' do?
* Given a screenshot of read alignments from IGV, identify if they are DNA or RNA and point to a SNP. 

## Lesson 14-17 Python

* Why is python a good language to learn for anyone? Why is it particularly good for biology?
* Who created python and when? What was it named after?
* What is the design philosophy behind python? (Name some general principles)
* 'Whitespace matters in python.' What does this mean?
* What is the big deal with python 3 vs python 2? What is backward compatibility? What are benefits and drawbacks to maintaining backward compatibility?
* What is anaconda and what does it offer?
* What are some useful python modules? Why is it helpful to have modules (libraries) of code to use?
* What is a variable?
* What is a special character in a string? Give an example.
* Python data types - int, str, float, bool - name each and give an example
* What is a string? How do you specify a string in python?
* What is the difference between an interger and a float?
* What is the difference between a function and a method?
* Given a bit of code, identify a variable, a comment, a string, an argument, a method, a function.
* Why don't we use shell scripting for all programming?
* Indexing in python (we saw this for lists and strings) - how does it work? What number is the first index? Is it inclusive/exclusive for a range of numbers? Give a string or a list and an index range, determine what part of the string or list would be returned.

## Lesson 18

* How is mRNA selected/enriched for sequencing? (2 ways depending on whether there is a poly-A tail)
* What is the advantage to strand specific sequencing?
* 'RNASeq gives you relative abundance only.' What does this mean? 
* What are some biases common to RNASeq data?
* What are biological vs technical replicates? Which is more important for typical RNASeq projects? Why? Why is your paper likely to be rejected if you have only one biological rep per treatment?
* You should try to avoid pooling biological replicates for sequencing (ie not individually barcoding). Why? 
* What are lane effects and how can you avoid them if you are running samples on multiple lanes in your experiment?
* How does 3'RNASeq (also known as 3'TagSeq) different from "normal" RNASeq? What are the advantages and disadvantages to this method?
* What is a gff file? What type of data does it store? Give examples of the data.
* GFF files have a hierarchical structure (parent/child) between entries. Describe why this is useful.

## Lesson 19-20

* What types of things are usually normalized in RNASeq count data? Which is the most important?
* What is RPKM?
* Why do highly expressed or very differentially expressed genes an important consideration when normalizing?
* What is meant by transcript level quantification (vs gene level quantification?)
* What is BUSCO?

## Lesson 21

* Coming soon

## Lesson 22

* Coming soon
