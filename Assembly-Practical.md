## Choose your own adventure!
We're going to try an experiment. Go to [this spreadsheet](https://docs.google.com/spreadsheets/d/1XDd2kr1z__ODX-0hYW20Xq7b2RjQ5ODIN72b9xyuGyk/edit?usp=sharing) and sign up for a k-mer value. Keep track of what you signed up for.

## Assembly
~~~
mkdir 7_abyss
ln -s ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
ln -s ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
~~~

Now we will write a submission script. Assemblies need more RAM than most bioinformatic tasks, so its almost always necessary to submit to newton and include a large RAM request. In general, smaller k needs less RAM but yields a less good assembly. **Don't forget to change the k value to the one you signed up for!**
~~~
#$ -N abyss
#$ -cwd
#$ -S /bin/bash
#$ -q short*
#$ -l mem=10G

module load abyss
abyss-pe k=48 name=DRR021342 \
in='DRR021342_1.trimmed.paired.fastq DRR021342_2.trimmed.paired.fastq'
~~~

## Generate basic stats
~~~
cd ../../
mkdir software
https://github.com/sanger-pathogens/assembly-stats/releases
wget https://github.com/sanger-pathogens/assembly-stats/archive/v1.0.0.tar.gz
 tar xvzf v1.0.0.tar.gz
 cd assembly-stats-1.0.0/
module load cmake
mkdir build
cd build
cmake -DINSTALL_DIR:PATH=/lustre/projects/staton/teaching/epp622/e_coli_inversion/software/assembly-stats-1.0.0/bin ..
make install

cd ../../analysis/7_abyss/
../../software/assembly-stats-1.0.0/bin/assembly-stats DRR021342-scaffolds.fa
~~~


## Quality analysis

I forgot to get this installed on Newton as well. We can all use an installation in my directory for now.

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
  less assembly_report/report.txt
~~~

Check out the [QUAST manual](http://quast.bioinf.spbau.ru/manual.html). There are lots of options. There are also html files you can transfer to your computer to examine.

##Compare our assembly to the real reference

Quast will also compare our assembly to the real ref.
