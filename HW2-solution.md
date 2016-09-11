## Q1

* grep -w 'of' haiku.txt


## Q2

* __ethane.pdb__ and __octane.pdb__: `grep 0.001 *`


## Q3

* 83 lines: `grep 'ATOM' * | wc -l`


## Q4
* solution 1: `find . -name '*t*' | sort`
* solution 2: `ls | grep "t" | sort`

## Q5

* PstI(13509): `grep "CTGCAG" GA3_S3.R1.trimmed.paired.fasta | wc -l`
* SbfI(329): `grep "CCTGCAGG" GA3_S3.R1.trimmed.paired.fasta | wc -l`
* MspI(56903): `grep "CCGG" GA3_S3.R1.trimmed.paired.fasta | wc -l`

## Q6

* PstI(13746): `grep -o "CTGCAG" GA3_S3.R1.trimmed.paired.fasta | wc -l`
* SbfI(329): `grep -o "CCTGCAGG" GA3_S3.R1.trimmed.paired.fasta | wc -l`
* MspI(62523): `grep -o "CCGG" GA3_S3.R1.trimmed.paired.fasta | wc -l`

## Q7

choose B

```
==> cubane.pdb <==
COMPND      CUBANE

==> ethane.pdb <==
COMPND      ETHANE

==> methane.pdb <==
COMPND      METHANE

==> octane.pdb <==
COMPND      OCTANE

==> pentane.pdb <==
COMPND      PENTANE

==> propane.pdb <==
COMPND      PROPANE
==> cubane.pdb <==
END

==> ethane.pdb <==
END

==> methane.pdb <==
END

==> octane.pdb <==
END

==> pentane.pdb <==
END

==> propane.pdb <==
END
```

## Q8

* `Hello`

## Q9

* `The content of the three files`

## Q10

* `grep "GGGCCC" $@`

You can also use a `for loop` to do this. But the script above is enough. 
