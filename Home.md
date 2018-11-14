Welcome to EPP 622/ LFSC 696 Bioinformatics Applications
--------------------------------------------------------
The purpose of this site is to provide a resource for students and instructors participating in the course.

~[Syllabus Version 1](https://github.com/mestato/epp622/blob/master/2018/EPP622-2018syllabusv1.pdf)~

[Syllabus Version 2](https://github.com/mestato/epp622/blob/master/2018/EPP622-2018syllabusv2.pdf) - Two students had conflicts with December 5th, so we'll have the last day of presentations on Dec 11th.

[[Final Project Instructions]] - Posted 11/14/18, the full instructions are here for sure
* [Video](https://youtu.be/G5xzhenP1xs) of in class project instructions

## Course Materials
1. [[Wednesday, August 22nd, 2018 - Introduction/ACF Registration]]
2. [[Monday, August 27, 2018 - Shell I]]
3. [[Wednesday, August 29, 2018 - Shell II]]
4. [[Wednesday, September 5, 2018 - Shell IV]]
   * [Video](https://youtu.be/CSCtML53KC4)
5. [[Monday, September 10, 2018 - BLAST]]
   * This video is essentially useless as the screen share quits about 10 minutes in, and you can't see the slides or the terminal. :( [Video](https://youtu.be/vX_DVBlQA20)
6. [[Wednesday, September 12, 2018 - Shell V]] - No class meeting, ACF Down, see materials
7. [[Monday, September 17, 2018 - Shell Test]] - see assigned times
8. [[Wednesday, September 19, 2018 - DNASeq I]]
   * [Video](https://youtu.be/oYZfUuzpcpM)
9. [[Monday, September 24, 2018 - DNASeq II]]
   * [Video](https://youtu.be/kChHsxuTa48)
10. [[Wednesday, September 26, 2018 - DNASeq III]]
    * [Video](https://youtu.be/TOn7rijnRD4)
11. [[Monday, October 1, 2018 - DNASeq IV]]
    * [Video](https://youtu.be/wM_j_7bsnlc)
12. [[Wednesday, October 3, 2018 - DNASeq V]]
    * [Video](https://youtu.be/8vBD_ESZCn0)
13. Monday, October 8, 2018 - TEST 1
14. [[Wednesday, October 10, 2018 - Python Intro & Python I Practical]]
    * [Video](https://youtu.be/C4HtogcFgPU)
15. [[Monday, October 15, 2018 - Python II]]
    * [Video](https://youtu.be/Wer4MStpqyI)
16. [[Wednesday, October 17, 2018 - Python III]]
    * [Video](https://youtu.be/97qBbJkLFDA)
17. [[Monday, October 22, 2018 - Python IV]]
    * [Video](https://youtu.be/eX659BuPfIs)
18. [[Wednesday, October 24, 2018 - RNASeq I]]
    * ~~[Video of lecture](https://youtu.be/cAIEe8j_FWI) **Fixed link**~~
    * [Video of lecture](https://youtu.be/y75OJM970I8) **Maybe fixed for real this time?**
    * [Video of lab](https://youtu.be/nXRfyb3rG0A)
    * [[RNASeq I Qsub script]] - if you need to generate the files from the lab
    * [[Instruction of alignment visualization by IGV]]
19. [[Monday, October 29, 2018 - RNASeq II]]
    * [Video of lecture](https://youtu.be/cQ4w6i1n3NQ)
    * [Video of lab](https://youtu.be/HPuhUP2F6Xo)
20. [[Wednesday, October 31, 2018 - RNASeq III]] 
    * [Video](https://youtu.be/rIowkmqwLgc)
21. [[Monday, November 5, 2018]] - Guest Lecture - **Project Proposal Due!**
    * [Video](https://youtu.be/XostfkFjwEo)
22. [[Wednesday, November 7, 2018]] - Guest Lecture
    * [Video](https://youtu.be/-tobYPdpHkY)
23. Monday, November 12, 2018 - Test 2
24. Wednesday, November 14, 2018 - Work on Project - See above for project instructions
25. Monday, November 19, 2018 - Work on Project
26. Wednesday, November 21, 2018 - Work on Project - No in class meeting
27. Monday, November 26, 2018 - Work on Project
28. Wednesday, November 28, 2018 - Project Presentations
29. Monday, December 3, 2018 - Project Presentations
30. Wednesday, December 11, 2018 - Project Presentations



## Quick Reference
Log in to ACF:

   `   ssh yourusername@duo.acf.tennessee.edu`

[[Create a handy shortcut for logging in so you don't have to type as much]]

---

Qsub to the Debug Queue (the third version!):

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount`

---

After qsub, if you have problems with line wrappings, try

`resize`

---

Class directory on ACF:

`/lustre/haven/courses/EPP622-2018Fa`

---

Your folder in the class directory on ACF:

`/lustre/haven/courses/EPP622-2018Fa/yourusername`

## Study Guides

* [[Study-Guide-for-Test-1]]
* [[Study-Guide-for-Test-2]]

## Books
You don't have to buy a book for this course, but these are great resources.
* [Practical Computing for Biologists by Haddock and Dunn](http://practicalcomputing.org/)
* [Python for Biologists by Jones](https://pythonforbiologists.com/)

## Extra Credit Opportunities
Attendance at OIT or ACF training for a topic related to the course. Get the instructor to email me that you attended. 5 points added to a test grade. See [OIT Schedule of Training](https://oit.utk.edu/Training/Pages/default.aspx) 

* [R Basics, Thursday, 09/06/18 9:00am - 12:00pm](https://workshop.utk.edu/workshopinfo.php?workshop=420)
* [R for Machine Learning, Tuesday, 09/25/18, 9:00am - 11:00am](https://workshop.utk.edu/workshopinfo.php?workshop=264)
* [UT BRC Workshop: Microbial Genomes Atlas (MiGA) Web-server and Metagenome-Annotated Genomes (MAGs), Thursday, 10/4/18, 1:00pm - 5:00pm](https://docs.google.com/forms/d/e/1FAIpQLSfEiBvjR6gv22AoWMnl3vYQQulT39vugjNSv5cqjalTaBH_Zw/viewform)
* [Introduction to Python, Thursday, 11/15/18, 12:40pm - 2:40pm](https://workshop.utk.edu/workshopinfo.php?workshop=427)

For other trainings, send them to the instructor for approval and to be added to the list.

## Final Presentations
* Wednesday November 28th, 2:30-4:30
* Monday December 3rd, 2:30-4:30
* Tuesday December 11th, 2:45-4:45

## Instructor Links
* [[2016 Course wiki page]]
* [[software install notes]]