Lesson 2 Homework
-----------------

Upload to blackboard by Wednesday, September 7th, 11:59pm.

1. Consider the haiku.txt example file from lesson 3. What command would you use to print lines containing the word "of" but not lines containing words with "of" inside them, such as "software"?

2. For each of the files in the data/users/nelle/data/molecules directory, which files contain '0.001'? 

3. For each of the files in the data/users/nelle/data/molecules directory, how many lines contain "ATOM"? (If you need to copy it again, it is located at `/lustre/projects/staton/teaching/epp622/2/data/Users/nelle/molecules`).

4. You would like to know What are all the files in the /data/users/nelle/data/molecules whose file name includes the letter t. The you would like to sort that list. What single command would you use to get this result?

5. You have just received sequence data. (Located at 
/lustre/projects/staton/teaching/epp622/3/GA3_S3.R1.trimmed.paired.fasta). You would like to discover restriction enzyme cut sites in this sequence data.For each of the following restriction enzymes (PstI, SbfI and MspI), how many lines in the file have the specified cut sites? (One answer per RE and it is safe to assume the names of each sequence in the files will not match). 

	PstI: CTGCAG
	
	SbfI: CCTGCAGG
	
	MspI: CCGG


6. (Continued from 5). Grep returns the number of lines that have a pattern, not the total instances of a pattern in a file. (So if a pattern is on the same line twice, that is only reported as 1 match). Knowing this, what is the total number of times each RE cut site is contained in the file? (Hint: Investigate the grep man pages for the -o flag. And then think about using a pipe to another tool. Google is a great resource too.)

	PstI: CTGCAG
	
	SbfI: CCTGCAGG
	
	MspI: CCGG



7. In the molecules directory (from the lesson), you have a shell script called `script.sh` containing the 
following commands:

	~~~
	head $2 $1
	tail -n $3 $1
	~~~

	While you are in the molecules directory, you type the following command:

	~~~
	./script.sh '*.pdb' -1 -1
	~~~

	Which of the following outputs would you expect to see? (Or create the script and find out! Don't forget to change the permissions to allow you to execute the script.)

	A. All of the lines between the first and the last lines of each file ending in `*.pdb`in the molecules directory
	
	B. The first line of each file ending in `*.pdb` in the molecules directory and then the last line of each file ending in `*.pdb` in the molecules director
	
	C. The first line of each file in the molecules directory and then the last line of each file in the molecules directory

	D. An error because of the quotes around `*.pdb`


8. What does `./example.sh "Hello"` print to the terminal if example.sh contains the following lines:

	~~~
	# Script 1
	echo $1
	~~~
	
9. Assume you have a `data` directory containing three files: `fructose.dat`, `glucose.dat`, and `sucrose.dat`. Describe what `./example.sh *.dat` would print to the terminal if example.sh contains the following lines:
	
	~~~
	# Script 2
	
	for filename in $@
	do
    	cat $filename
	done
	~~~

10. Write a short script that accepts a set of files on the command line and processes each by printing all the lines from each file that contain the text "GGGCCC".

Attribution
-----------
This material is made available under the [Creative Commons Attribution license](https://creativecommons.org/licenses/by/4.0/legalcode). Much of the material has been adapted from lessons by [Software Carpentry](http://software-carpentry.org/lessons.html).
