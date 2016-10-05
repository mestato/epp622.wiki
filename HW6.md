##HW6
**UPDATE**

The reads have changed from the (not working) SRA SRR030257 to SRR4342154. New due date of Wednesday, October 12th.

**Due Wednesday, October 12th**

This is one big project, with multiple parts for points. Start early - the assembly may take some time to complete.

1. Using the command line, download the paired end reads associated with the SRA SRR4342154. Provide the commands you used to download the data. (2 points)

2. Don't worry about trimming. Assemble the reads using abyss and the k-mer assigned to you. [Look up your k-mer here](https://docs.google.com/spreadsheets/d/1zikPChlQhF_x4gZNUL0bUrT7gdQ3rAAv4y61RCZtYzE/edit?usp=sharing). Look at the stats provided by Abyss and enter the needed values on the spreadsheet. (6 points)

3. What command line did you use to run abyss? (2 points)


###Extra Credit (biopython)
EC. (1 point)
Write a biopython script to convert a fastq file named ninjaDog.fastq to a fasta file named ninjaDog.fasta.

EC. (3 points)
Take this example script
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

Add code to use the Bio.SeqUtils package to determine the GC content of the sequence and print it. Please provide the code.