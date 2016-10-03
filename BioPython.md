Biopython is a set of tools written in python for computational molecular biology. The [biopython web site](http://www.biopython.org) provides an online resource for modules, scripts, and web links for developers of Python-based software for life science research.

This tutorial is based largely on the much larger and more comprehensive [Biopython Tutorial and Cookbook](http://www.csc.kth.se/utbildning/kth/kurser/DD2397/appbio09/docs/BioPython.pdf)

Its installed on newton, and you can us it by loading python 3:
~~~
module load python/3.5.1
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

~~~{python}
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
~~~{python}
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

~~~{python}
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

~~~{python}
rom Bio import SeqIO

fasta_file = open("HG2G.fasta")
for seq_record in SeqIO.parse(fasta_file, "fasta") :
        print(seq_record.id)
        print(str(seq_record.seq))
        print(len(str(seq_record.seq)))
        print("---------")
fasta_file.close()
~~~

## More sequence manipulations

Extract subseqs. Python already lets us do that with regular strings, so we need to get the sequence part of the object, convert it to a string, then we can use the normal range operation.

~~~{python}
from Bio import SeqIO
fasta_file = open("HG2G.fasta")
for seq_record in SeqIO.parse(fasta_file, "fasta") :
       	orig_seq = str(seq_record.seq)
       	subseq = orig_seq[0:5]
       	print(seq_record.id)
       	print(subseq)
       	print("----------")
fasta_file.close()
~~~

We can get GC content with another package
~~~{python}
from Bio import SeqIO
from Bio.SeqUtils import GC

fasta_file = open("HG2G.fasta")
for seq_record in SeqIO.parse(fasta_file, "fasta") :
    gc_content = GC(seq_record.seq)
    print(seq_record.id)
    print(str(gc_content) + "%")
fasta_file.close()
~~~

Reverse complement (only legit for nucleotide seqs)
~~~{python}
from Bio import SeqIO

fasta_file = open("HG2G.fasta")
for seq_record in SeqIO.parse(fasta_file, "fasta") :
    rc = seq_record.seq.reverse_complement()
    print(seq_record.id)
    print(seq_record.seq)
    print(rc)
fasta_file.close()
~~~

If you have a nucleotide seq, you can translate it:
~~~{python}
from Bio import SeqIO

fasta_file = open("HG2G.fasta")
for seq_record in SeqIO.parse(fasta_file, "fasta") :
    prot = seq_record.seq.translate()
    print(seq_record.id)
    print(prot)
fasta_file.close()
~~~


## Convert file formats

Lets get a genbank formatted file to practice on.
~~~
cp /lustre/projects/staton/teaching/epp622/example.gbk .
~~~

The code to convert this to fasta:
~~~{python}
from Bio import SeqIO
in_handle = open("example.gbk", "r")
out_handle = open("example.fasta", "w")
SeqIO.write(SeqIO.parse(in_handle, "genbank"), out_handle, "fasta")
in_handle.close()
out_handle.close()
~~~


## More complex example
What if you wanted to read in a fasta file, reverse complement it and then write the new seqs to a fasta file? We can do that.

~~~{python}
from Bio.SeqRecord import SeqRecord
from Bio import SeqIO

## Take a SeqRecord object and create a new SeqRecord 
## object with the same information, but reverse complement 
## the sequence.

def make_rc_record(record) :
       	rc_rec = SeqRecord(seq = record.seq.reverse_complement(), \
       		id = "rc_" + record.id, \
       		name = "rc_" + record.name, \
       		description = "reverse complement")
       	return rc_rec

##-------------

in_handle = open("HG2G.fasta", "r")
out_handle = open("HG2G.RC.fasta", "w")

for seq_record in SeqIO.parse(in_handle, "fasta") :
       	seq_record_rc = make_rc_record(seq_record)
       	SeqIO.write(seq_record_rc, out_handle, "fasta")
in_handle.close()
out_handle.close()
~~~

## Final thoughts
The full power of python (and BioPython) requires some more in depth learning. You need to understand python data structures such as lists and dictionaries. With those tools you can expand to doing much more, such as select a few records from a fasta file based on a list of their names.
