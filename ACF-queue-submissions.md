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

2. You submit the job file. (The resource manager software is called [Torque](http://www.adaptivecomputing.com/products/torque/), and the scheduler is [Moab](http://www.adaptivecomputing.com/moab-hpc-basic-edition/)). 

3. The resource manager will find the requested resources on the compute cluster and will reserve them for your job. If enough resources are not currently free, the manager will hold your job and periodically check if sufficient resources have become available.

4. Once the required resources have been reserved, the manager will automatically execute your calculation for you using the shell script that you provide as part of your job file, on a compute node.

5. As the calculation runs, the manager will save log files for your job.

6. When the calculation is finished, the job will be deleted from the Grid Engine and the resources that it was using will be freed. You can now look at the calculation output for your result.

## All the specifics

You'll want to go through the [ACF running jobs page](http://www.nics.utk.edu/computing-resources/acf/running-jobs), but here's a brief overview. 

### Structure of the submission script
The header contains information about scheduling - how, when, where. The header lines always start with `#PBS some stuff`. These lines are followed by the commands you want the computer to run.

## Example 1

Lets write a script that does something very quick. It prints the information about the computer (This is the computer that the job runs on) and then sleeps for 30 seconds. Store this in a file called example1.qsh. I like to use the qsh suffix to remind me that the job needs to be submitted to the queue instead of run on the command line directly.

~~~
#PBS -A ACF-UTK0085
#PBS -q debug
#PBS -l nodes=1,walltime=0:01:00

cd $PBS_O_WORKDIR

uname -a
sleep 30
~~~

You always must specify the account, the number of nodes and the wall time. You can optionally specify many other things, such as the project account number, where to write output and error files, computer features, etc.

By default your job is sent to the batch queue, but in this case, we are submitting to the debug queue. Queues are used by the batch scheduler to aid in the organization of jobs. There are currently two queues - 'batch' and 'debug'. The ACF has set aside four Rho nodes for debug jobs. Debug jobs are limited to one hour of walltime. For anything other than a few minutes of work, you would want to use the regular batch queue.

It is best to always execute cd $PBS_O_WORKDIR as the first command. This makes sure your script runs from the same directory you are submitting it from.

Submitting can be done with the command qsub.

~~~
qsub example1.qsh
~~~

You can check on the status with qstat
~~~
qstat
~~~

Status symbols:
~~~
E	Exiting after having run
H	Held
Q	Queued
R	Running
S	Suspended
T	Being moved to new location
W	Waiting for its execution time
C	Recently completed (within the last 5 minutes)
~~~

Log files should appear in the directory as soon as the job is finished. You will have one log file for errors and one for normal output.

## Example 2 

Lets request a specific computer type and send an email when the job is done. And lets do something real this time. First, we'll copy some files:

~~~
cp ../../Tree_reads/* .
~~~

Now lets write a script that will run fastQC on the sugar maple files. Call it example2_fastqc.qsh

~~~
#PBS -A ACF-UTK0085
#PBS -q debug
#PBS -l nodes=1,walltime=0:10:00
#PBS -m ae
#PBS -M mstaton1@utk.edu

cd $PBS_O_WORKDIR

uname -a 

module load fastqc
fastqc -t 2 -o . Sugar_maple_control_RNA_R1.fastq  Sugar_maple_control_RNA_R2.fastq

~~~

## Example 3 - run a for loop

A for loop can run many jobs at once. 

**You must scale the number of jobs to the computer**

If you request a beacon node, it has 36 CPUs while a rho node has 40. So you could run at least that many jobs on those nodes (1 job per CPU, as long as the software doesn't use more than one cpu).

Make example_3.qsh

~~~
#PBS -A ACF-UTK0085
#PBS -l nodes=1,walltime=0:10:00,feature=rho
#PBS -N fastqc

cd $PBS_O_WORKDIR

uname -a

module load fastqc

for file in *fastq
do
   echo $file
   fastqc -t 2 -o . $file & 
done

wait

~~~

The ampersand (&) causes the job to be run in the background so that all the fastqc jobs run at once. The wait at the bottom of the script forces the script to continue waiting until every job is done.

At this point we've moved a bit beyond the level of scripting I teach in this class. But hopefully many of you are now starting to see the power of being able to write scripts and will continue to learn more from classes or on your own!

Lets check out the qsub script I used to do all the kmer assemblies for abyss at once. (You don't have to run this, just a look for fun)

~~~
#PBS -A ACF-UTK0085
#PBS -l nodes=1,walltime=2:00:00

cd $PBS_O_WORKDIR

for k in `seq 26 4 68`; do
	mkdir k$k
	time /lustre/haven/courses/EPP622-2018Fa/software/abyss-2.1.1/install/bin/abyss-pe \
	-C k$k \
	name=ecoli-k$k \
	k=$k \
	in='/lustre/haven/courses/EPP622-2018Fa/mstaton1/e_coli_fixed/analysis/2_trimmomatic/DRR021342_1.trimmed.paired.fastq /lustre/haven/courses/EPP622-2018Fa/mstaton1/e_coli_fixed/analysis/2_trimmomatic/DRR021342_2.trimmed.paired.fastq' \
	>& output_k$k.txt &
done

wait

~~~