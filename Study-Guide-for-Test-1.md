### Lesson 1
* What is meant by the terms "modern biology" or "contemporary biology"?
* What is an algorithm?
* In terms of science, what is reproducibility? Why is it important?
* What are techniques to do reproducible computational research?
* What is linux? how is it different from unix?
* What is a linux "flavor"? 
* What is a shell or a terminal?
* What are CLI and GUI? 
* Why learn the command line?

### Lesson 2
* What is a bit? a byte?
* What is a processor? A core? A CPU vs a GPU? What does multithreaded mean?
* RAM vs hard drive - what are they and how are they different?
* HPCs - single server vs parallel/distributed. What does that mean? (Puzzle example)
* If a problem is "embarrassingly parallel", what does that mean?
* Draw a basic diagram of an HPC with users, a login node/head node, compute nodes, queue of jobs.
* What is ssh? What is sh?
* What does a grid engine or scheduler do?

### Lesson 3
* Why is it important to organize files?
* Draw an example of the organization of projects we use in class (project folder, raw data folder, analysis folder, numbered individual analysis step folders)
* Documentation is important in all science. What are some types of documentation you would want for sequence data, for example?
* What are the three user groups and the three permission types that can be set in linux? What does the execute permission mean for a file vs a folder?

### Lesson 4
* What is metadata?
* What are the three international nucleotide sequence databases? What is a primary database vs a community database? What is the INSD for the US? Within that overall database, what is the name of the database specifically for next generation sequence data?
* Next generation sequence data submitted to NCBI must have 4 components - name/briefly describe each.
* What is fastq-dump? (What command line tool do you use to download NCBI SRA data?)
* What are two of the most comprehensive protein databases?
* What types of data might be a community database? 

### Lesson 5
* Describe fasta format.
* Given two "strings" or words, create a dotplot.
* How is a dotplot relevant to sequence alignment?
* Given an alignment and a scoring algorithm, compute the score. Example:

~~~
1 for match
0 for A/G or C/T conversion
-1 for other conversions
-3 to open a gap
-1 for each additional nucleotide in the gap after the first one

A  C  T  G  A  A  G  T  -  -  T  T
A  C  C  G  A  T  G  T  T  C  T  T
1  1  0  1  1 -1  1  1 -3 -1  1  1  = 3
~~~

* What are gap open vs gap extension penalties? Why are gap open penalties weighted higher than gap extension penalties?
* What is a PAM or BLOSUM matrix? (Know general principle, don't need to know what acronyms stand for) Why is this a better way to score amino acid alignments than using something more basic like +1 for a match and -1 for a mismatch?
* what is global vs local alignment?
* What is a heuristic algorithm?
* What does BLAST stand for? What does it do?
* BLASt has many programs, why do some employ a six frame translation?
* BLAST returns HSPs - what are those? Why is there more than one HSP between one query and one database entry?
* What is an e value? 

### Lesson 6

* What does the suffix "ome" mean when attached to a word?
* Next generation vs third generation sequencing - 3 main differences, names of primary technologies (3 mentioned in class).
* Illumina vs PacBio - What is the error profile? What are read lengths?
* What is paired end sequencing? How is it important/beneficial over single end?
* What is multiplexing? How is it done?
* What would you want to learn about sequencing chemistry prior to data analysis?
* Describe/label the parts of fastq file.
* FASTQ quality - what is the phred score? why were the numbers mapped to a single characters?

### Lesson 8
* What is an example workflow for whole genome resequencing, if you want to discover variants? 
* What is GBS/RAD and how is it different from whole genome resequencing? (Just know that general principles not specific differences of the two - know what acronyms stand for, that they are both reduced representation methods, save money by repeatedly sampling the same smaller set of genomic regions, based on REs)
* What is bisulfite sequencing? What are you trying to accomplish and how does the sequence itself change?
* What are some goals of examining the quality of sequence data? What questions are you asking?
* What are some goals of trimming sequence data? What exactly do you want to trim? Why?
* Why use a sliding window in quality trimming?

### Lesson 9
* For NGS data, why do we need short read mappers instead of BLAST? How are short read mappers different?
* How do you choose a good bioinformatics software package (among the usually many different options)?
* What is indexing?
* What type of data is stored in SAM format? (no need to memorize columns or anything, just know the general gist of information - reads, quality values, alignments, reference location)
* What types of information are stored in SAM header (ditto above)
* what is bam format? why would you use bam instead of sam?
* what do sam and bam stand for (acronyms?)

### Lesson 10
* What are some problems that make SNP/indel calling difficult?
* Why are indels more difficult to call correctly than SNPs?
* GATK as well as other tools ofter include the step of marking duplicate reads prior to variant calling. Why?
* What is indel realignment and why do we want to do it prior to calling variants?
* What is a genotype likelihood? What types of information are taken into account when calculating it?
* What is imputation?
* What type of data is stored in vcf format? (no need to memorize columns or anything, just know the general gist of information - variant, location in reference, depth, reference and alternate variant, genotype for as many samples as needed by adding columns)
* what is bcf format? why would you use bcf instead of vcf?
* what do vcf and bcf stand for (acronyms?)