HW1
---
Upload to blackboard by Monday August 29th. 

Consider the filesystem below. 
![](https://github.com/mestato/epp622/blob/master/HGGfilesystem.jpg)

1. You type `pwd`. The terminal returns `/home/Trillian/robots/Marvin`. Your home directory is `/home/Trillian`. You wish to return to your home directory. Which of these commands will work? (More than one answer may be correct, specify yes or no for each)

   a. cd ~

   b. cd ..

   c. cd ../..
   
   d. cd /home/Trillian

2. You type `pwd`. The terminal returns `/home/Trillian`. What will `ls ../Zaphod` display?

3. You haven't changed directories (i.e. you type `pwd` and the terminal still returns `/home/Trillian`). You wish to move the robots directory inside of the spaceships directory. What command will accomplish this?

4. You haven't changed directories (i.e. you type `pwd` and the terminal still returns `/home/Trillian`). What is the absolute path to poemA.txt?

5. You haven't changed directories (i.e. you type `pwd` and the terminal still returns `/home/Trillian`). What is a relative path to the folder Zaphod?

6. You are now in the directory /home/Zaphod/VogonData (i.e. you type `pwd` and the terminal returns `/home/Zaphod/VogonData`). Write a for loop to concatenate all of the text files that begin with "poem" into a file named "VogonPoetry.txt". 


7. The remaining questions are about a set of files you need to download and examine. Copy this directory and all of its contents to your home directory on newton:

   ~~~
   `/lustre/projects/staton/teaching/epp622/2/mangled_reads/`
   ~~~

   Inside that directory, there are files of RNA sequence reads. The reads come in pairs (forward and reverse). For each library (GA2, GA3, GA4) there should always be the same number of forward reads (file R1) and reverse reads (R2). 

   Uncompress any compressed files and report size of each of the 6 uncompressed files in human-readable format.

8. What command would you use to remove write permissions from both GA2 read files for everyone?

9. Which pair of read files from the same library do not have the same number of lines? 

10. Write a single line command that will find the 2 files which have the least number of lines. (Hint, this line will use 3 basic file manipulation commands joined by pipes).


	


Attribution
-----------
This material is made available under the [Creative Commons Attribution license](https://creativecommons.org/licenses/by/4.0/legalcode). Some material has been adapted from lessons by [Software Carpentry](http://software-carpentry.org/lessons.html).

