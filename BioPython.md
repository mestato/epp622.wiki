## Biopython
Biopython is a set of tools written in python for computational molecular biology. The [biopython web site](http://www.biopython.org) provides an online resource for modules, scripts, and web links for developers of Python-based software for life science research.

This tutorial is based largely on the much larger and more comprehensive [Biopython Tutorial and Cookbook](http://www.csc.kth.se/utbildning/kth/kurser/DD2397/appbio09/docs/BioPython.pdf)

Its isntalled on newton, currently only works with python 2 (have asked to have fixed):
~~~
module load biopython
~~~

### Background: IUPAC codes
Sometimes we have ambiguous nucleotides in a sequence. To represent this, there is an official code to represent this ambiguity, the [IUPAC nucleotide code](http://www.bioinformatics.org/sms/iupac.html)

The IUPAC protein code is the one we've been using all semester and that you've probably seen before - it specifies the individual letter codes for each amino acid.

### Working with sequences

Lets create a short python that stores a sequence object and prints it.

What should a sequence object include? At a minimum, we need
* an id
* an alphabet (nt or aa?)
* the sequence itself

Some other optional things to include:
* a name
* a description
* database cross references (maybe its represented in NCBI or SwissProt?)
* annotation such as references

All of this is handled by the SeqRecord object in Biopython.

~~~
from Bio.Seq import Seq
my_seq = Seq("AGTACACTGGT")
print my_seq
~~~