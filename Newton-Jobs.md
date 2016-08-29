Newton Jobs
=============
Log in to a head node and create a directory for this lesson

~~~{.bash}
$ mkdir newton_jobs
$ cd newton_jobs
~~~


## Submitting Simple Jobs
The default allocation for a newton job is 1 CPU and 2 Gb of RAM.

Create a job file "test.sge". Put the following contents in it:

~~~{.output}
#$ -N Test
#$ -cwd
#$ -S /bin/bash
#$ -q short*

hostname
echo "Hello, Newton!"
sleep 30
~~~

The format of the job file has two parts. Lines starting with "#$" indicate resource requests or other options to provide to the Grid Engine. All other lines are normal shell script lines and describe how the Grid Engine should execute your calculation.

In this job file, we provide three options:

* "-N Test" gives the job a name. We prefer to use upper-case for the name because this makes our log files easier to remove later.
* "-cwd" tells the Grid Engine to execute the job from the current directory (~/newton_jobs)
* "-q short*" tells the Grid Engine what queue in which to execute the job


A "queue" in the Grid Engine is a group of machines that provide a resource. On Newton, the queues are named according to how much job execution time (wallclock run time) they provide to each job. When you request a queue by name, you are implicitly tell the Grid Engine how long you expect the calculation to take. In this example, we request the short* queue which provides a maximum runtime of 2 hours per job. The medium* queues provide 24 hours of runtime, and the long* queues provide unlimited runtime.

The last three lines of this job file are the shell script lines that will be executed by the Grid Engine to start your calculation. In this case, it will run the "hostname" command to print out the name of the compute node the job runs on. It will print "Hello, Newton!", and then run the "sleep" command to make the job take a bit longer (This is so we can see its status). We can test each of these on the command line to see what they do

~~~{.bash}
$ hostname
$ echo "Hello, World!"
$ sleep 30
~~~

Once we have a job file, we submit it to the Grid Engine using the "qsub" command. This is the command that interprets all job file options, and you can read about the allowed options by using "man qsub" and in the [Newton User Documentation](https://newton.utk.edu/doc/Documentation/). Job submissions are usually done from the head node.

~~~{.bash}
$ qsub test.sge
~~~

#### qstat

qstat can be used to monitor the job. After the job is submitted, it will start off in the "queued and waiting" ("qw" in the status field) state and later change to the "running" state once sufficient resources become available ("r" in the status field).

~~~{.bash}
$ qstat
~~~

Note the output also tells you time of submission if its in qw state. Once it begins running, it tells you the time it began, the queue, and the individual machine. 

#### Getting output
As the job runs, it is free to write output to any storage areas that you have access to on the cluster (in this case your home directory). The Grid Engine will also capture the output (what would normally be written to the terminal) and any errors from your job and put them into two log files in the current working directory. The names for these log files take the format (jobname).e(jobid) and (jobname).o(jobid). See the log files for the example:

~~~{.bash}
$ ls -l
~~~

The file Test.e(somenumber) has zero size, so I know that there were no error messages during the job. Here are the contents of the output log:

~~~{.bash}
$ cat Test.o(somenumber)
~~~

~~~{.output}
Warning: no access to tty (Bad file descriptor).
Thus no job control in this shell.
chi01.local
Hello, Newton!
~~~

The first two lines are normal and expected warnings that indicate that the job was executed as a batch job (no tty or console was available for interactive input during the job). This means that you cannot execute command that require interactive input (like inputting a password). The third line of output was printed from the "hostname" command in our job file shell script. It shows that the job executed on the compute node named chi05. Note that this is consistent with the queue name that was returned by the qstat command while the job was running. The final line is from the second line of our script, echoing "Hello, Newton!".

## Submitting a Parallel Job
Now that we have successfully executed a simple test job, we can now try something that uses the power of the compute cluster.

So called "embarrassingly parallel" tasks are an easy way to make use of the many CPUs available on the Newton cluster, and the Grid Engine make creating these types of jobs very easy. These types of jobs are can be easily run across many simultaneous instances of a program and get a result back more quickly than if you ran a single instance. These tasks must have a high degree of execution independence: they don't need to communicate with other instances of the program during execution. This allows them to be executed out of sequence and with different starting times. Some examples suitable tasks are BLAST and read alignment to a genome.

Geri Ragghianti has conveniently provided a set of test files to demonstrate this. Copy the sample data directory to your local directory:

~~~{.bash}
$ cp -R /lustre/projects/workshop/array .
$ cd array
$ ls -l
~~~

The array submission script is in array.sge. Take a look at the contents with cat.

~~~{.bash}
$ cat array.sge
~~~

The directory contains a number of data files (random data content). The task is to compute a checksum on each of the files using the "md5sum" utility. The first three lines of the job file are the same options used in the first example, and the fourth line sets up this job as an array job.

The option "-t 1-10" tells the Grid Engine to execute the job ten separate times. It assigns a unique task ID number to each instance (in this case numbered 1 through 10). Then in the shell script portion of the job file we can reference this task ID to do sometime. The environment variable $SGE_TASK_ID contains this value. In this job, we use the variable to build up the name of the data file in the command-line arguments to the md5sum command.

Submit the job:
~~~{.bash}
$ qsub array.sge
~~~

Start monitoring with qstat.

~~~{.bash}
qstat
~~~

You may see the jobs are split between a running state (r) and a transfer state (t), which means they are about to start running. Each task is displayed on a separate line while running. This is because each task could be running on a different compute node. 

After all tasks are finished, you will see that many new files have been created. Each tasks gets its own independent output and error files. 
If you look at the output, you should see the expected pair of warning messages followed by the output of the md5sum (the data file checksum). 

~~~{.bash}
$ cat Array.o(somenumber).6
~~~

In a normal workflow, we would need to merge the results from all tasks together to get a final result. 

You could do something like this:

~~~{.bash}
$ cat Array.o* > final_output.txt
~~~

But that would append all the error messages to the output file. Instead you could do this:

~~~{.bash}
$ tail -q -n +3 Array.o5557502.* > final_output.txt
$ cat final_output.txt
~~~

We've modified the tail command with two flags. 

Can you use the man pages to figure out how the tail command works with those flags?

## Submitting an MPI Parallel Job
Try out your new Linux and Newton skills by [following Geri's instructions](https://newton.utk.edu/doc/Documentation/Workshops/IntroductionToHPC/Hello) to download an MPI program and execute it on newton. 

## Attribution
This material was adapted from [the newton HPC training material](https://newton.utk.edu/doc/Documentation/Workshops/IntroductionToHPC/).
