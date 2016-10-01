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

All of this is handled by the SeqRecord object in Biopython. Here is a script to create and print a minimal seq record for a nucleotide sequence:

~~~
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import IUPAC

nt_record = SeqRecord(Seq("ATTCGAATTGCGGAATGCCCGGG",
                   IUPAC.ambiguous_dna),
                   id="contig52")
print(nt_record)
~~~

Note I chose to specify the ambiguous DNA code, which uses the R, W, S, etc ambiguous nucleotides. You can also use [unambiguous or specify the extended IUPAC codes, which have even more information](http://biopython.org/DIST/docs/api/Bio.Alphabet.IUPAC-module.html).

Instead of printing the whole record, you can print just parts:
~~~
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import IUPAC

nt_record = SeqRecord(Seq("ATTCGAATTGCGGAATGCCCGGG",
                   IUPAC.ambiguous_dna),
                   id="contig52")
print("ID is :" + nt_record.id)
print("Seq is :" + nt_record.seq)
~~~

Here is a script to create and print a seq record for an aa sequence with some more detailed information:

~~~
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import IUPAC

aa_record = SeqRecord(Seq("MKQHKAMIVALIVICITAVVAALVTRKDLCEVHIRTGQTEVAVF",
                   IUPAC.protein),
                   id="YP_025292.1", name="HokC",
                   description="toxic membrane protein, small")
print(aa_record)
~~~

## Reading files of sequences
One of the biggest advantages of Biopython is the ability to read in many file formats and print reads into new formats. Lets start by reading a fasta file. 
~~~
cp /lustre/projects/staton/teaching/epp622/HG2G.fasta .
~~~

We need another biopython package for this - SeqIO. IO stands for input/output.

~~~
from Bio import SeqIO
file_ = open("HG2G.fasta")
for seq_record in SeqIO.parse(handle, "fasta") :
    print(seq_record.id)
    print(repr(seq_record.seq))
    print(len(seq_record))
    print("----------")
handle.close()
~~~