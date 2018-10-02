## Resources

**[The main documentation for the ACF](http://www.nics.utk.edu/computing-resources/acf)**

We've already seen a bit of:
 * [Access and Login](http://www.nics.utk.edu/getting-started/access)
 * [Software](https://www.nics.utk.edu/computing-resources/acf/software)
 * [Data Transfer](http://www.nics.utk.edu/computing-resources/data-transfer)

Now, you'll need to pay particular attention to:
  * [Running Jobs](http://www.nics.utk.edu/computing-resources/acf/running-jobs)

If you plan to use the ACF after this class is over, read it all!

## Overview

We have learned how to write scripts to run command line programs or other programs. This allows us to save our work and to run things without retyping all the commands. This is also how you can submit jobs for the ACF to run while you aren't interactively logged into the terminal. Here's the deal:

1. You create a file that describes all the resources that your calculation needs and details on how to execute your programs (a shell script). This file (resource request plus shell script) is called a "job file".

2. You submit the job file to the queue 

3. The Grid engine will find the requested resources on the compute cluster and will reserve them for you job. If enough resources are not currently free, the Grid Engine will hold your job and periodically check if sufficient resources have become available.

4. Once the required resources have been reserved, the Grid Engine will automatically execute your calculation for you using the shell script that you provide as part of your job file.

5. As the calculation runs, the Grid Engine will save log files for your job.

6. When the calculation is finished, the job will be deleted from the Grid Engine and the resources that it was using will be freed. You can now look at the calculation output for your result.

## All the specifics

You'll want to go through the [ACF running jobs page](http://www.nics.utk.edu/computing-resources/acf/running-jobs), but here's a brief overview. 

## Example 1

Lets write a script that does something very quick. It prints the information about the computer (This is the computer that the job runs on) and then sleeps for 30 seconds.

~~~
uname -a
sleep 30
~~~

Submit

Monitoring

Log Files

## Example 2 - request a specific computer type

## Example 3 - run a for loop

A for loop can run many jobs at once. 

**You must scale the number of jobs to the computer**