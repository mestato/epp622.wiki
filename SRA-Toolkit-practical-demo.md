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

Its there as sra-tools. But I tested it last night and its not working :( . It will be fixed soon, but if this happened to you, you can always try to install software yourself in your home directory. Lets go find it at 

	http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software

Check it out in your browser. Hmm, which version do you need?

To save us some time, I have installed sra toolkit in `/lustre/projects/rnaseq_ws/epp622_apps/sratoolkit.2.5.2-centos_linux64/`

I selected the CentOS version and gunzipped it. Thats it! (Its not always this easy to install software, but it sure is nice when it is).

It comes with A LOT of different tools. Executable tools are often stored in a directory called "bin", which stands for binary.

~~~{.bash}
	ls /lustre/projects/staton/software/sratoolkit.2.3.5-2-centos_linux64/
	ls /lustre/projects/staton/software/sratoolkit.2.3.5-2-centos_linux64/bin/
~~~

There is [lots of documentation on how to use the toolkit](http://www.ncbi.nlm.nih.gov/Traces/sra/?view=toolkit_doc). Lets get some data

~~~{.bash}
/lustre/projects/staton/software/sratoolkit.2.3.5-2-centos_linux64/bin/fastq-dump SRR1778760
~~~

Check out the file this yielded. This is actually still a bit odd - usually paired reads are broken out into two files: a file with all the forward reads and a file with all the reverse reads.  The SRA toolkit will let you do this:

~~~{.bash}
/lustre/projects/staton/software/sratoolkit.2.3.5-2-centos_linux64/bin/fastq-dump --split-files SRR1778760
~~~