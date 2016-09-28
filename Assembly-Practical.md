## Set up
Start by logging into newton and getting an interactive session.
~~~
qrsh 
~~~

At the end of the last class period, we finished trimming the read files. 

_**If you weren't here on Monday or you aren't sure your files are correctly trimmed, here are [[instructions to get the materials|Lesson11CatchUp]]. This will give you a clean copy of the directory from the end of the previous class.**_


## Choose your own adventure!
We're going to try an experiment. Go to [this spreadsheet](https://docs.google.com/spreadsheets/d/1XDd2kr1z__ODX-0hYW20Xq7b2RjQ5ODIN72b9xyuGyk/edit?usp=sharing) and sign up for a k-mer value. Keep track of what you signed up for.

## Assembly
~~~
cd e_coli/analysis
mkdir 7_abyss
cd 7_abyss
ln -s ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
ln -s ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
~~~

Now we will write a submission script. Assemblies need more RAM than most bioinformatic tasks, so its almost always necessary to submit to newton and include a large RAM request. In general, smaller k needs less RAM but yields a less good assembly. **Don't forget to change the k value to the one you signed up for!**. Put this in a file called assembly.qsh:
~~~
#$ -N abyss
#$ -cwd
#$ -S /bin/bash
#$ -q short*
#$ -l mem=10G,h_vmem=10G
#$ -pe threads 2

module load abyss
abyss-pe k=48 np=2 name=DRR021342 \
in='DRR021342_1.trimmed.paired.fastq DRR021342_2.trimmed.paired.fastq'
~~~

## Quality analysis

I forgot to get this software installed on Newton. We can all use an installation in my directory for now.

Make a new directory to hold QUAST
~~~
  cd ..
  mkdir 8_quast
  cd 8_quast
~~~

Run QUAST:
~~~
/lustre/projects/staton/software/quast-4.3/quast.py \
-o report \
--threads 1 \
../7_abyss/k48/DRR021342-scaffolds.fa 
~~~

and then look at the report:
~~~
less report/report.txt
~~~

Check out the [QUAST manual](http://quast.bioinf.spbau.ru/manual.html). There are lots of options. There are also html files you can transfer to your computer to examine. I would recommend transferring the whole report directory. 

##Compare our assembly to the real reference

Quast will also compare our assembly to the real ref.

~~~
/lustre/projects/staton/software/quast-4.3/quast.py \
-o reportRef \
--threads 1 \
 -R ../../raw_data/GCF_000005845.2_ASM584v2_genomic.fna \
../7_abyss/DRR021342-scaffolds.fa 
~~~