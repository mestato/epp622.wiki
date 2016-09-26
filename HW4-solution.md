## 1. 

```
-word_size
```

## 2.

```
## make database
makeblastdb -in human.1.protein.faa -dbtype prot
## query
blastp -query NM_001191303.fa -db human.1.protein.faa -out NM_001191303_vs_human_blast_results.txt
```

```
                                                                      Score     E
Sequences producing significant alignments:                          (Bits)  Value

  gi|7706635|ref|NP_057274.1| cornulin [Homo sapiens]                 580     0.0
```

## 3.

* __`N50 = 20`__

* python script to calculate N50: `calcN50.py`
* Usage: `python ./calcN50.py "[1, 1, 3, 5, 10, 20, 26]"`
```
import sys


contigs = eval(sys.argv[1])
contigs.sort()
contigs.reverse()

half_contigs = []
for N50 in contigs:
        half_contigs.append(N50)
        if sum(half_contigs) > sum(contigs)/2:
                print "Total length: " + str(sum(contigs))
                print "Half length: " + str(sum(contigs)/2)
                print "Cumulative sum to current contig: " + str(sum(half_contigs))
                print N50
                break
```

## 4.

* __`assert add_two_numbers(1,2) == 3`__ 


* python script: `add_two_numbers.py`
* usage example: `python ./add_two_numbers.py 1 4`
```
import sys

def add_two_numbers(a, b):
        return(a+b)

assert add_two_numbers(1,2) == 3

print add_two_numbers(int(sys.argv[1]), int(sys.argv[2]))
```

## 5.

* python 2 version: `0`
* python 3 version: `0.533333333333`


## 6. Answer

```
from __future__ import division
```

## 7.

```
return round(at_content, 2)
```

## 8.

```
from __future__ import division

def convert_dna_to_rna(dna):
  rna = dna.replace("T", "U").replace("t", "u")
  return rna

DNA = "atgGCGGTCAACGTTTTTTCCG"
print(convert_dna_to_rna(DNA))
```

## 9. EC_A

```
from __future__ import division

res = ["GAATTC", "CTGCAG", "GAAGA"]
dna = "CGCGTTTGCTGCAGCAATCAGCCCTGATTTCTCCATTGTTTCCTGTCAGTGGACTTATATTTCCCATCTTTATCGAAGAATGGACTGAACAAAAGCATCGAAAAATTCACTCTGGCTATTCCCAAATCGGTTGACTATAGCAAGAATTCCGGTATCAGCTCCACTTGT"

for RE in res:
  i = dna.find(RE)
  print(RE + ": " + str(i))
```

## 9. EC-B

```
def get_re_indices(DNA, RE):
  for RE in res:
    i = DNA.find(RE)
    print(RE + ": " + str(i))
```