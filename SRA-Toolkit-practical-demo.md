SRA Toolkit
===========

Log into Newton, get an interactive session on a compute node. Lets make a directory to practice downloading sra data

~~~{.bash}
mkdir sra_practice
cd sra_practice
~~~

The NCBI SRA documentation says that one good way to download SRA data is to use the SRA Toolkit. Lets check if it is installed on Newton:

~~~{.bash}
module avail
~~~

Its there as sra-tools. 
~~~
module load sra-tools
~~~


There is [lots of documentation on how to use the toolkit](http://www.ncbi.nlm.nih.gov/Traces/sra/?view=toolkit_doc), but we only need one very useful utility, fastq-dump. This will grab a set of raw reads from NCBI and dump them as fastq files into your directory. Lets get some data!

~~~{.bash}
fastq-dump SRR1778760
~~~

Check out the file this yielded. This is actually still a bit odd - usually paired reads are broken out into two files: a file with all the forward reads and a file with all the reverse reads.  The SRA toolkit will let you do this:

~~~{.bash}
fastq-dump --split-files SRR1778760
~~~

What if you just want to check out a file, see about read lengths and format and such? You can't use head, because you don't already have the file. Fastq-dump will also let you do that.

~~~
fastq-dump -X 5 -Z SRR390728
~~~

-X indicates to send just the first 5 reads

-Z indicates to print to the terminal (standard out) instead of saving to a file
