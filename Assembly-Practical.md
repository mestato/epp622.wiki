## Assembly
~~~
mkdir 7_abyss
ln -s ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
ln -s ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
~~~

Now we will write a submission script. Assemblies need more RAM than most bioinformatic tasks, so its almost always necessary to submit to newton and include a large RAM request. In general, smaller k = less RAM and less good assembly.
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
Make a new directory to hold QUAST
~~~
  mkdir 7_quast
  cd 7_quast
~~~

Run QUAST:
~~~
  /lustre/projects/rnaseq_ws/apps/quast-3.0/quast.py ../6_assembly/output_dir/scaffolds.fasta -o assembly_report
~~~

and then look at the report:
~~~
  less assembly_report/report.txt
~~~

You should see:
~~~
  All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

  Assembly                   scaffolds
 # contigs (>= 0 bp)        267
 # contigs (>= 1000 bp)     222
 Total length (>= 0 bp)     4485831
 Total length (>= 1000 bp)  4472802
 # contigs                  234
  Largest contig             99460
 Total length               4481899
 GC (%)                     50.77
 N50                        33818
 N75                        17667
 L50                        41
 L75                        87
 # N's per 100 kbp          27.06
~~~

Check out the [QUAST manual](http://quast.bioinf.spbau.ru/manual.html)

##Compare our assembly to the real reference

