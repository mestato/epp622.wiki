Lesson 3 Homework
-----------------

#### 1. Write a single line of python code that creates a list that holds these three strings, in this order. (1 point)


		Fraxinus pennsylvanica
		Castanea mollissima
		Quercus rubra
	
#### 2. Which element of that list would be printed by: (1 point) *Provide just the printed result*

		print(trees[-1])
		
#### 3. Write a simple loop to print each element of the trees list (2 points) *Provide a bit of code*

#### 4. What numbers are specified by `range(1, 31, 4)`? (1 point) *Provide a list of numbers*

#### 5. This script has two errors. You can assume that input_seqs.txt exists and has lines of text. Fix so that it does not have any errors. (2 points) *Provide the fixed code*: 

		file_name = "input_seqs.txt"
		restriction_enzyme = "CTGCAG"

		file_contents = open(file_name)
		for seq in file
    		index = seq.find(restriction_enzyme)
    		print(index)
    		

#### 6. This script has three errors. You can assume that input_seqs.txt exists and has lines of text. Fix so that it does not have any errors. (3 points) *Provide the fixed code*:

        # open the input file
        file = open("input_seqs.txt")

        # open the output file
        output = open("trimmed.txt")

        # go through the input file one line at a time
        for dna in file:
            # calculate the position of the last character
            last_character_position = len(DNA)
            # get the substring from the 15th character to the end
            trimmed_dna = dna[14:last_character_position]
            # print out the trimmed sequence
            output.write(trimmed_dna)
            # print out the length to the screen
            print("processed sequence with length " + len(trimmed_dna))

#### Extra Credit
Script (5 points): Write a script that reads in a file of sequences (input_seqs.txt, which has one sequence per line), finds the index where the adapter starts in the sequence, and prints the index of each adapter from each sequence in individual lines to a new file called indices.txt.

Adapter sequence:
"ATCTCGTATGCCGTCTTCTGCTTG"

#####To test:

For this contents of input_seqs.txt (formatting is weird, aim for one sequence per line):

		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAACATGCAATCCCGCGAATCATCCAAGCATACAAAGAAAAACACAAAGATAGGTAAAGCACCCACGACTATGCCTCCTCA
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAAAAAAAAAAAACGACAAAAGAAAAACGACAAACCACAAAATAACGCAGTGAAGACGAAAAGATCGCTAGTGAAGACGC
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAAAAAAATGCTTGGAGCTCATAGATGTACCTACCCTGAGAGAAAGGAAAGAAACGGCGGCAAAATAGGGGAGGATGAAA
		GAAGAAGATGACGACGGCAGTGATGAGGAGGAAGAGGAGGACGTAGAACCGGAGAGTGGTAGTCGGAGATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAACACCCAAGATGCC
        GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAAAAAAAAAAAAAAGAAAAACAATCGCACACACCCCCACAAATATACCCTGCAACAAAACGTCACCAACACAAAACTAC
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAAAAAAAAAAGAAGAGAAAACCGAAAAAAGGTGTGTATGACGCAACTACAATCGGCAAATGGGTAAACAATCACACAAA
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAATTCTCAACCTCTTCTTCTGATGAACTAACTTTCAAAAGCAAGAATTTGACCTCAGCTTCAACAATTCTGAGTTCCGATTC
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAAAAAAAAAAAAAAGAAAAAGGAAAAAAAAATACAAAAAACAACAAAAACACGAATAGGCGAGCAACGAGAAAGACA
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAACAACTCTCAACTCTTTCTCCTACCATTTTCCTTCCCTCCTTCCCTCCAACTACACTCTTCCCGCTCCCTCTCCTATTAAAC
		GATCGGAAGAGCACACGTCTGAACTCCAGTCACGCCAATATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAAAACTACACAACCCCGGCTCTTTAATAAAAACCCCACACCCTTCTTATATAACCATCCTTTATCATATTCACATACCA

should create indices.txt with this contents:

		39
		39
		39
		106
		39
		39
		39
		41
		39
		39
