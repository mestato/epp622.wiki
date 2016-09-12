BLAST
====

## Log in and get data
Log into newton but DO NOT get an interactive session (yet).
	ssh userid@newlogin.newton.utk.edu
	

wget doesn't work on interactive sessions. Lets start by downloading some data.

Grab some data to play with. Grab some cow and human RefSeq proteins:

	wget ftp://ftp.ncbi.nih.gov/refseq/B_taurus/mRNA_Prot/cow.1.protein.faa.gz
	wget ftp://ftp.ncbi.nih.gov/refseq/H_sapiens/mRNA_Prot/human.1.protein.faa.gz
	
This is only the first part of the human protein files -  there are 24 files total for human. (However, this is all the cow sequences in one file).

Now we can get an interactive session on newton.


	qrsh
	hostname

## Interactive session and load session

BLAST is available through the module system:

~~~
module load blast
~~~

You can check that you now have all the blast programs you might need (blastp, blastx, etc). Lets download the data we need for this lesson. 

~~~
blastn -version
blastp -help
~~~

Make a directory to hold our blast lesson

~~~
	cd ~
	mkdir blast_examples
	cd blast_examples
~~~

##Protein vs Protein on the command line

Get back to the blast example folder

	cd blast_examples

The database files are both gzipped, so lets unzip them

	gunzip *gz
	ls

Take a look at the head of each file:

	head cow.1.protein.faa 
	head human.1.protein.faa 
	

Note that the files are in fasta format, even though they end if ".faa" instead of the usual ".fasta". This NCBI's way of denoting that this is a fasta file with amino acids instead of nucleotides.
	
How many sequences are in each one?

	grep -c '^>' cow.1.protein.faa
	grep -c '^>' human.1.protein.faa 
   
This grep command uses the c flag, which reports a count of lines with match to the pattern. In this case, the pattern is a regular expression, meaning match only lines that begin with a >.

This is a bit too big, lets take a smaller set for practice. Lets take the first two sequences of the cow proteins, which we can see are on the first 8 lines

	head -8 cow.1.protein.faa > cow.small.faa
	
Now we can blast these two cow sequences against the set of human sequences. First, we need to tell blast about our database. BLAST needs to do some pre-work on the database file prior to searching. This helps to make the software work a lot faster. Because you installed your own version of the sotware, you need to tell the shell where the software is located. Use the full path and the makeblastdb  command:

	~/software/ncbi-blast-2.2.31+/bin/makeblastdb -in human.1.protein.faa -dbtype prot
	ls
	
Note that this makes a lot of extra files, with the same name as the database plus new extensions (.pin, .psq, etc). To make blast work, these files, called index files, must be in the same directory as the fasta file.

Now we can run the blast job. We will use blastp, which is appropriate for protein to protein comparisons.

	~/software/ncbi-blast-2.2.31+/bin/blastp -query cow.small.faa -db human.1.protein.faa -out cow_vs_human_blast_results.txt
	
Take a look at the results in nano. Note that there can be more than one match between the query and the same subject. These are referred to as high-scoring segment pairs (HSPs).

Lets also take a look at the help pages. Unfortunately there are no man pages (those are usually reserved for shell commands, but some software authors will provide them as well), but there is a text help output

	~/software/ncbi-blast-2.2.31+/bin/blastp -help
	
To scroll through slowly

	~/software/ncbi-blast-2.2.31+/bin/blastp -help | less
	
To quit the less screen, press the q key.

Parameters of interest

	-evalue # Default is 10?!?
	-outfmt
	
Lets get only very meaningful matches with a different output format:

	 ~/software/ncbi-blast-2.2.31+/bin/blastp \
	 -query cow.small.faa \
	 -db human.1.protein.faa \
	 -out cow_vs_human_blast_results.tab \
	 -evalue 1e-5 \
	 -outfmt 7

Check out the results with nano.

Tab delimited has these default columns:

	qseqid 		Query sequence ID
	sseqid		Subject (ie DB) sequence ID
	pident		Percent Identity across the alignment
	length 		Alignment length
	mismatch 	# of mismatches
	gapopen 	Number of gap openings
	qstart 		Start of alignment in query
	qend 		End of alignment in query 
	sstart 		Start of alignment in subject
	send		End of alignment in subject
	evalue 		E-value
	bitscore	Bit score

I find it very useful to add in the subject sequence description to the tabular output. If you go through help some more, you will find that you can decide which types of output you would like in the tab delimited file and what order they should be in. For example:

	~/software/ncbi-blast-2.2.31+/bin/blastp \
	-query cow.small.faa \
	-db human.1.protein.faa \
	-out cow_vs_human_blast_results.tab \
	-evalue 1e-5 \
	-outfmt "7 std stitle" 

Lets try a medium sized data set next
	
	head -201 cow.1.protein.faa > cow.medium.faa
	 
What size is this db?

	grep -c '^>' cow.medium.faa 
	
Lets run the blast again, but this time lets not have the comment lines, and lets return only the best hit for each query. 

	~/software/ncbi-blast-2.2.31+/bin/blastp \
	-query cow.medium.faa \
	-db human.1.protein.faa \
	-out cow_vs_human_blast_results.tab \
	-evalue 1e-5 \
	-outfmt "6 std stitle" \
	-max_target_seqs 1
	
##Protein vs Protein - submitting a job to Newton with threads

Lets write a script to submit a large BLAST job on newton. Since it is large and we don't want to wait for it to finish, we can write a newton submission script

	nano newton_threaded_blast.qsh

Inside this file put:

	#$ -N blast
	#$ -q medium*
	#$ -cwd
	#$ -pe threads 8
	~/software/ncbi-blast-2.2.31+/bin/blastp \
	-query cow.medium.faa \
	-db human.1.protein.faa \
	-out cow_vs_human_blast_results.THREADED.tab \
	-evalue 1e-5 \
	-outfmt "6 std stitle" \
	-num_threads 8
	
Now run:


	qsub newton_threaded_blast.qsh

Note - this is limited by the number of cores per node. Check out the [newton technical details page](https://newton.utk.edu/bin/view/Main/ClusterOverview). You can't request more threads than there are cores in a single machine.
	
##Protein vs Protein - submitting a job to Newton using parallel processors


Lets say you wanted to run an even bigger job, and you'd like to use many cores, more than any individual node has. We can split the query file up into pieces and run each piece as an independent job. (This is a great example of embarrassingly parallel!)

First, lets get a python script to divide our input file into smaller pieces. I used [the code and instructions from this page on biopython](http://biopython.org/wiki/Split_large_file) to write the script. Copy it into your directory.

	cp /lustre/projects/staton/teaching/epp622/7/split_seqs.py .
	
~~First, we need to load some software.~~

~~module load python/2.7.3~~

~~module switch intel-compilers/2013.1.3~~

~~module load biopython~~
	
~~We currently have to use python 2 with biopython - I've emailed Geri about getting an upgrade. The newest biopython should work with python 3.~~

All of the above worked until this morning, when I emailed Geri, and then it all got broken. So we'll use my lab's version of python and biopython. Hopefully, the biopython module loading will get sorted out and start working again soon.


Lets split the files. This script splits the files into groups of 1,000.


	/lustre/projects/staton/software/ActivePython-2.7.8/bin/python split_seqs.py cow.1.protein.faa
	
How many got created?

	ls
	
How big are they?

	grep -c '^>' group_25.fasta

And lets write a new newton script that will launch 71 independent jobs.

	nano newton_parallel_blast.qsh

This is the code:

	#$ -N blast
	#$ -q medium*
	#$ -t 1-71
	#$ -cwd
	~/software/ncbi-blast-2.2.31+/bin/blastp \
    -query cow.1.protein.faa.$SGE_TASK_ID \
    -db human.1.protein.faa \
    -out cow_all_vs_human_blast_results.tab.$SGE_TASK_ID \
    -evalue 1e-5 \
    -outfmt "6 std stitle"

And run:
	
	qsub newton_parallel_blast.qsh

Once running, each job should take less than 10 minutes. You can check out the number of hits per file:

	wc -l cow_all_vs_human_blast_results.tab.*
	
If you want to concatenate all the hits together into one file, you can use cat. (This is one of the reasons to not get the headers on the tab-delimited output, so that when you merge the files together, you don't have headers sprinkled throughout the final file.

	cat cow_all_vs_human_blast_results.tab.* > cow_all_vs_human_blast_results.tab
	