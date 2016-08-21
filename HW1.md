HW1
---

Upload to blackboard by Monday August 28th. All questions are about a set of files you need to download and examine.

Copy this directory:


	/lustre/projects/staton/teaching/epp622/2/mangled_reads/

Inside that directory, there are files of RNA sequence reads. The reads come in pairs (forward and reverse). For each library (GA1, GA2, GA3, etc) there should always be the same number of forward reads (file R1) and reverse reads (R2). 
	
-Decompress and report size of each file in human-readable size.
-Report the size of the directory after de-compressing
-Report permissions.
-How to change the permission?
-loop over files and get the head of each
-wc
-


1. Which pair of read files from the same library do not have the same number of lines? Note that you cannot use wc on a compressed file; it needs to be de-compressed to work correctly.

2. Download this file from the internet:

	http://www.hardwoodgenomics.org/sites/default/files/tmp/abstract.txt

	How many words are there in the abstract?

3. How many lines are there in the abstract?

4. In our current directory, we want to find the 3 files which have the least number of lines. Which command listed below would work?

	A. `wc -l * > sort -n > head -3`
	
	B. `wc -l * | sort -n | head 1-3`
	
	C. `wc -l * | head -3 | sort -n`
	
	D. `wc -l * | sort -n | head -3`

5.  A file called `animals.txt` contains the following data:

	~~~
	2012-11-05,deer
	2012-11-05,rabbit
	2012-11-05,raccoon
	2012-11-06,rabbit
	2012-11-06,deer
	2012-11-06,fox
	2012-11-07,rabbit
	2012-11-07,bear
	~~~

	What is in final.txt after running the command below?

	~~~
	cat animals.txt | head -5 | tail -n 3 | sort -r > final.txt
	~~~

6. Suppose that `ls` initially displays:

	~~~
	fructose.dat    glucose.dat   sucrose.dat
	~~~

	What is the output of:

	~~~
	for datafile in *.dat
	do
	   ls $datafile
	done
	~~~

	
7. In another directory, where `ls` returns:

	~~~
	fructose.dat    glucose.dat   sucrose.dat   maltose.txt
	~~~

	What would be the output of the following loop?

	~~~
	for datafile in *.dat
	do
    	cat $datafile >> sugar.dat
	done
	~~~

	A.  All of the text from `fructose.dat`, `glucose.dat` and `sucrose.dat` would be concatenated and saved to a file called `sugar.dat`.
	
	B.  The text from `sucrose.dat` will be saved to a file called `sugar.dat`.
	
	C.  All of the text from `fructose.dat`, `glucose.dat`, `sucrose.dat` and `maltose.txt` would be concatenated and saved to a file called `sugar.dat`.
	
	D.  All of the text from `fructose.dat`, `glucose.dat` and `sucrose.dat` would be printed to the screen and saved to a file called `sugar.dat`



Attribution
-----------
This material is made available under the [Creative Commons Attribution license](https://creativecommons.org/licenses/by/4.0/legalcode). Much of the material has been adapted from lessons by [Software Carpentry](http://software-carpentry.org/lessons.html).

