
There could still be low quality SNPs in this file, lets do some basic filtering
~~~
bcftools filter -s LowQual -e '%QUAL<20 || DP>100' DRR021342.raw.vcf > DRR021342.flt.vcf
~~~

## SNPEff

We have to manually install the software in our home directories, this is based on [these directions](http://snpeff.sourceforge.net/download.html)
~~~
cd ~
mkdir software
cd software
wget http://sourceforge.net/projects/snpeff/files/snpEff_latest_core.zip
unzip snpEff_latest_core.zip
~~~

~~~
mkdir 6_snpEff
cd 6_snpEff
~~~

To find a database (over 20,000 represented)
~~~
java -jar /data/apps/snpeff/4.2/snpEff.jar databases | grep -i Escherichia_coli
~~~
This produces a lot files - a lot of E coli strains have been sequenced. Lets search by our particular reference
~~~
java -jar /data/apps/snpeff/4.2/snpEff.jar databases | grep -i  GCA_000005845
~~~


Fix genome sequence name
~~~
sed 's/NC_000913.3/Chromosome/' DRR021342.flt.vcf  > DRR021342.flt.renamed.vcf
~~~

Lets run snpEff with our genome and filtered vcf file. This will output a new vcf file with the functional annotations.
~~~
java -Xmx4g -jar ~/software/snpEff/snpEff.jar GCA_000005845.2.29 ../5_samtools/DRR021342.flt.vcf > DRR021342.flt.ann.vcf
~~~

Extensive [SnpEff documentation](http://snpeff.sourceforge.net/SnpEff_manual.html#trouble)

## Assembly
~~~
mkdir 7_abyss
module load abyss
ln -s ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
ln -s ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
abyss-pe k=48 name=DRR021342 in='DRR021342_1.trimmed.paired.fastq DRR021342_2.trimmed.paired.fastq'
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


## Deeper quality analysis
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

The QUAST manual is located [http://quast.bioinf.spbau.ru/manual.html here].

==Compare our assembly to the real reference==


We can use QUAST to see how well we did versus the real reference. 
~~~
 /lustre/projects/rnaseq_ws/apps/quast-3.0/quast.py  -R ../raw_data/NC_012967.1.fasta ../6_assembly/output_dir/scaffolds.fasta -o comparison_report
~~~