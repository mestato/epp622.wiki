Put this into a file called mapping.qsh:

~~~
#PBS -A ACF-UTK0085
#PBS -q debug
#PBS -l nodes=1,walltime=1:00:00

cd $PBS_O_WORKDIR

module load star

STAR --runMode genomeGenerate     \
 --genomeDir ./genomeDir       \
 --genomeFastaFiles ../../raw_data/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa  \
 --runThreadN 16      \
 --sjdbGTFfile ../../raw_data/Arabidopsis_thaliana.TAIR10.28.gtf   \
 --sjdbOverhang 101 \
>& output_genomeGenerate.txt


STAR \
 --genomeDir genomeDir \
 --readFilesIn ../../raw_data/DRR016140_1.fastq ../../raw_data/DRR016140_2.fastq \
 --outFileNamePrefix alignment_output/DRR016140_  \
 --outSAMtype BAM SortedByCoordinate     \
 --runThreadN 16 \
>& output_star_mapping.txt

~~~

Launch on the acf using the command:

~~~
qsub mapping.qsh
~~~