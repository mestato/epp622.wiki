## Set Up
Start a project directory (inside your home directory)
~~~
mkdir e_coli
cd e_coli
~~~

Get software
~~~
module load sra-tools trimmomatic bwa fastqc
~~~


Download data
~~~
mkdir raw_data
cd raw_data
fastq-dump --split-files DRR021342
~~~

## Quality and Stats
Lets examine the files.
~~~
wc -l DRR021342_1.fastq
wc -l DRR021342_2.fastq
head DRR021342_1.fastq
tail DRR021342_1.fastq
~~~

## Quality Examination
We can use FASTQC to generate a report summarizing many quality statistics.
~~~
cd ..
mkdir analysis
cd analysis
mkdir 1_fastqc
cd 1_fastqc
fastqc -t 2 -o . DRR021342_1.fastq
fastqc -t 2 -o . DRR021342_2.fastq
~~~

The -t flag specifies number of threads and the -o flag specifies where to put the output files.


Copy the fastqc results to your computer to check the quality with either scp or FileZilla.
From a terminal on your computer (not newton!)
~~~
scp login.newton.utk.edu:~/e_coli/analysis/1_fastqc/*html .
~~~

Open these files and see what kind of quality we have. Looks like we have a few quality issues, especially with R2.

##Trimming

New dir. Keep it clean and organized.

~~~
cd ..
mkdir 2_trimmmomatic
cd 2_trimmomatic
~~~

Now lets run trimmomatic with a reasonable quality cut off of 10:
~~~
trimmomatic PE \
../raw_data/DRR021342_1.fastq \
../raw_data/DRR021342_2.fastq \
DRR021342_1.trimmed.paired.fastq \
DRR021342_1.trimmed.unpaired.fastq \
DRR021342_2.trimmed.paired.fastq \
DRR021342_2.trimmed.unpaired.fastq \
ILLUMINACLIP:/data/apps/trimmomatic/0.36/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
~~~

Lets break that command down:
~~~
trimmomatic PE                     # Paired end mode
../raw_data/DRR021342_1.fastq      # first read
../raw_data/DRR021342_2.fastq      # second read
DRR021342_1.trimmed.paired.fastq   # output - first reads, part of pair, trimmed
DRR021342_1.trimmed.unpaired.fastq # output - first reads, not paired, trimmed
DRR021342_2.trimmed.paired.fastq   # output - second reads, part of pair, trimmed
DRR021342_2.trimmed.unpaired.fastq # output - second reads, not paired, trimmed
ILLUMINACLIP:/data/apps/trimmomatic/0.36/adapters/TruSeq3-PE.fa:2:30:10 # adapter file
LEADING:3                          # trim bases at the end of the read if they are less than quality value of 3
TRAILING:3                         # trim bases at the beginning of the read if they are less than quality value of 3
SLIDINGWINDOW:4:15                 # trim bases if the average quality over a 4 base window is less than 15
MINLEN:36                          # discard reads if they are less than 36 bases
~~~


## Check quality again
Another new directory.
~~~
cd ..
mkdir 3_fastqc
cd 3_fastqc
~~~

Now we run fastqc again, but specify the trimmed files instead of the raw files.
~~~
fastqc -t 2 -o . ../2_trimmomatic/DRR021342_1.trimmed.paired.fastq
fastqc -t 2 -o . ../2_trimmomatic/DRR021342_2.trimmed.paired.fastq
~~~

And once it completes, transfer files to your computer to view again.
~~~
scp login.newton.utk.edu:~/e_coli/analysis/3_fastqc/*html .
~~~

## Mapping
Lets make a mapping directory
~~~
mkdir 4_bwa
cd 4_bwa
~~~

Get the reference genome, which will use to map the reads against
~~~
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
gunzip GCF_000005845.2_ASM584v2_genomic.fna.gz
~~~

To use bwa to map the reads, we first need to index the genome
~~~
bwa index GCF_000005845.2_ASM584v2_genomic.fna
ls
~~~
After the `ls` command you should see some new files that are named like the reference, but with new suffixes.

Now we can do the alignment. 
~~~
bwa mem \
-t 2 \
-M \
GCF_000005845.2_ASM584v2_genomic.fna \
../2_trimmomatic/DRR021342_1.trimmed.paired.fastq \
../2_trimmomatic/DRR021342_2.trimmed.paired.fastq \
> DRR021342.sam
~~~

Check out the sam file with head and tail.

## Samtools (Visualizing the alignments)
[Samtools manual](http://www.htslib.org/doc/samtools.html) is a great place to start learning about this software.

~~~
module load samtools
~~~

Convert to sorted bam, then index
~~~
samtools sort -@ 2 -o DRR021342.bam DRR021342.sam
samtools index DRR021342.bam  
~~~

To view, we need to index the reference as well
~~~
samtools faidx ~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
~~~

Now we can try out the samtools viewer to see the mappings
~~~
samtools tview DRR021342.bam ~/e_coli/raw_data/GCF_000005845.2_ASM584v2_genomic.fna
~~~

## Samtools (Calling Variants)
This is going to produce a whole slew of new files, so lets create a new directory
~~~
cd ..
mkdir 5_samtools
cd 5_samtools
~~~

Get the software
~~~
module load bcftools
~~~

You first need to call samtools to produce the mpileup format, then pipe that to bcftools to do the actual variant calling. 
~~~
ln -s ../4_bwa/DRR021342.bam
ln -s ../../raw_data/GCF_000005845.2_ASM584v2_genomic.fna
samtools mpileup \
-uf GCF_000005845.2_ASM584v2_genomic.fna DRR021342.bam \
| \
bcftools call -mv > DRR021342.raw.vcf
~~~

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

## Generate stats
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