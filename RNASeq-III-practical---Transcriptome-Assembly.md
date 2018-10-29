## Install softwares through Anaconda

```
cd /lustre/haven/courses/EPP622-2018Fa/$USER
module load anaconda3
```

From your local computer open [anaconda cloud](https://anaconda.org/bioconda/), and search `salmon`, `numpy`, and `busco`

* Installing `salmon`

```
conda create --name salmon
source activate salmon
conda install -c bioconda salmon
source deactivate
```

* Installing `numpy`

```
conda create --name numpy
source activate numpy
conda install -c anaconda numpy
source deactivate
```

* Installing `busco`

```
conda create --name busco
source activate busco
conda install -c bioconda busco
source deactivate
```

### Working directories

Create some directories for our analysis

```
cd /lustre/haven/courses/EPP622-2018Fa/$USER
mkdir RNASeq_lab_III
cd RNASeq_lab_III
mkdir raw_data
mkdir trinity_assembly
```

Get raw data

```
cd raw_data
cp -r /lustre/haven/courses/EPP622-2018Fa/nsoltan1/rna_seq/3rd_sec/DRR021342* .
```

Create soft links within the analysis directory

```
cd ../trinity_assembly/
ln -s ../raw_data/DRR021342_1.fastq
ln -s ../raw_data/DRR021342_2.fastq
```


## Run Trinity assembler

* There are a number of required parameters
  
  ```
  --seqType <string>  :type of reads: (fa, or fq)
  --max_memory <string>  :suggested max memory to use by Trinity where limiting can be enabled.
  ```

* If paired reads:
  
  ```
  --left  <string>    :left reads, one or more file names (separated by commas, no spaces)
  --right <string>    :right reads, one or more file names (separated by commas, no spaces)
  ```

* Or, if unpaired reads:
  
  ```
  --single <string>   :single reads, one or more file names, comma-delimited (note, if single file contains pairs, can use flag: --run_as_paired )
  ```


* Other parameters of use?
  
  ```
  --SS_lib_type <string>  :Strand-specific RNA-Seq read orientation.
  --min_contig_length <int>  :minimum assembled contig length to report
  --CPU <int>  :number of CPUs to use, default: 2
  --jaccard_clip :high gene density, potential UTR overlap
  --trimmomatic :perform quality trimming of inputted fastq file
  ```

    Default string of `--trimmomatic` parameter is `"ILLUMINACLIP:$TRIMMOMATIC_DIR/adapters/TruSeq3-PE.fa:2:30:10 SLIDINGWINDOW:4:5 LEADING:5 TRAILING:5 MINLEN:25"`


* More parameters in: `Trinity --show_full_usage_info`


Now we have figured out the parameters, we can run the assembly software. But since, it takes long time to be completed, let's use the assembly I obtained few days ago. The command is also shown below.

Get an interactive session
```
qsub -I -A ACF-UTK0085 -q debug -l nodes=1,ppn:1
```

Load dependencies

```
module load jellyfish
module load bowtie2
module load samtools
source activate numpy
```

Run the assembler

```
module load trinity

Trinity \
 --seqType fq \
 --max_memory 6G \
 --left DRR021342_1.fastq \
 --right DRR021342_2.fastq  \
 --SS_lib_type FR \
 --CPU 1 \
 --min_contig_length 50 \
 --jaccard_clip
 --no_salmon
 --trimmomatic
```

### Run trinity through job submission to ACF

```
nano trinity_assembly.qsh
```

```
#PBS -S /bin/bash
#PBS -j oe
#PBS -A ACF-UTK0085
#PBS -l nodes=1,walltime=4:30:00

cd $PBS_O_WORKDIR

module load jellyfish
module load bowtie2
module load samtools
module load trinity
source activate numpy

Trinity \
 --seqType fq \
 --max_memory 5G \
 --left DRR021342_1.fastq \
 --right DRR021342_2.fastq  \
 --SS_lib_type FR \
 --CPU 2 \
 --min_contig_length 50 \
 --jaccard_clip
 --no_salmon
 --trimmomatic
```

```
chmod u+x trinity_assembly.qsh
qsub trinity_assembly.qsh
```

### Results

All the output files are placed into a directory named `trinity_out_dir`

The assembled transcripts can be found in

```
  ./trinity_out_dir/Trinity.fasta
```

The trinity assembly will take hours to finish even with very small datasets. We are going to use the results I generated a few days ago.

```
cp -r /lustre/haven/courses/EPP622-2018Fa/nsoltan1/RNAseq_lab_III/trinity_assembly/trinity_out_dir ./  ## This copies trinity results
```

A quick one line command to check the number of seqeunces in the file

```
grep -c '^>' ./trinity_out_dir/Trinity.fasta
```

## Assessing quality of assembly with Transrate

```
cd ../
mkdir transrate && cd transrate
```
  
* Run the software
  
  ```
  source deactivate
  source activate salmon-0.11.3

  /lustre/haven/courses/EPP622-2018Fa/softwares/transrate-1.0.3/transrate --assembly \
  ../trinity_assembly/trinity_out_dir/Trinity.fasta \
  --left ../raw_data/DRR021342_1.fastq  \
  --right ../raw_data/DRR021342_2.fastq \
  --loglevel debug
           
  ```
  
* Results

  ```
  cd transrate_results
  ```
  
* Modify results to make it more readable
  + option 1: copy and paste it into excel or google sheet
  + option 2: write a script
  ```
  head -1 assemblies.csv | awk 'BEGIN {FS=",";}{for(i=1;i<=NF;i+=1){print $i}}' > field_name.txt
  tail -1 assemblies.csv | awk 'BEGIN {FS=",";}{for(i=1;i<=NF;i+=1){print $i}}' > field_value.txt
  paste field_name.txt field_value.txt | column -s $'\t' -t
  ```

* [More transrate metrics description](http://hibberdlab.com/transrate/metrics.html#read-mapping-metrics)

## Assessing completeness of assembly by BUSCO

```
cd ../../
mkdir BUSCO && cd BUSCO
```

__Download Proteobacteria orthologs database__

```
wget https://busco.ezlab.org/datasets/proteobacteria_odb9.tar.gz
tar -xzf  *.gz
ln -s ../trinity_assembly/trinity_out_dir/Trinity.fasta
```

__Run the BUSCO software__

```
source deactivate
source activate busco-3.0.2

run_busco -i Trinity.fasta -l proteobacteria_odb9 -m genome -o busco-results
```

```
cat run_busco-results/short_summary_busco-results.txt
```


