### Working directories

Create some directories for our analysis

```
cd ~
mkdir RNAseq_assembly
cd RNASeq_assembly
mkdir raw_data
mkdir trinity_assembly
```

Get raw RNAseq data

```
cp -r /nics/c/home/nsoltan1/nsoltan1/class_BA/raw_data/DRR021342* ./raw_data
```

Create soft links within the analysis directory

```
cd trinity_assembly/
ln -s ../raw_data/* .
```

We will be using the assembler Trinity.


## Install Trinity through anaconda

```
module load anaconda3
cd ~/.conda/envs
conda create --name trinity-assembler
source activate trinity-assembler
conda install -c bioconda trinity
```
To make sure Trinity is installed, type
```
Trinity
```
You should see help documentation

## Run Trinity assembler

* There are a number of required parameters
  
  ```
  --seqType <string>  :type of reads: ( fa, or fq )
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
  --jaccard_clip high gene density, potential UTR overlap
  ```

Now we have figured out all our parameters, so lets run the assembly software. 

Get an interactive session
```
qsub -I -A ACF-UTK0085 -l nodes=1,walltime=24:00:00
```
Run the assembler

```
cd ~/RNASeq_assembly/trinity_assembly

Trinity \
 --seqType fq \
 --max_memory 6G \
 --left DRR021342_1.fastq \
 --right DRR021342_2.fastq  \
 --SS_lib_type FR \
 --CPU 1 \
 --min_contig_length 50 \
 --jaccard_clip
```

### Results

All the output files are placed into a directory named `trinity_out_dir`

The assembled transcripts can be found in

```
  ./trinity_out_dir/Trinity.fasta
```

The trinity assembly will take hours to finish even with very small datasets. We are going to use the results I generated a few days ago.

```
cp -r /nics/c/home/nsoltan1/nsoltan1/class_BA/RNAseq_assembly/trinity_assembly/trinity_out_dir ./  ## This copies trinity results
```

A quick one line command to check the number of seqeunces in the file

```
grep -c '^>' ./trinity_out_dir_copy/Trinity.fasta
```

## Assessing quality of assembly with Transrate

* Install software through anaconda

  First, previously activated anaconda environment `trinity-assembler` should be deactivated

  ```
  source deactivate trinity-assembler
  ```

  Then install Transrate

  ```
  cd ~/.conda/envs
  conda create --name transrate-QA
  source activate transrate-QA
  conda install -c bioconda transrate-tools 
  ```

  
* Run the software
  
  ```
  transrate --assembly trinity_out_dir/Trinity.fasta \
            --left DRR021342_1.fastq  \
            --right DRR021342_2.fastq > transrate_output
  ```
  
* Results

  ```
  cd transrate_output
  cat assemblies.csv
  ```
  
* Modify results to make it more readable
  + option 1: copy and paste it into excel or google sheet
  + option 2: write a script
  ```
  head -1 assemblies.csv | awk 'BEGIN {FS=",";}{for(i=1;i<=NF;i+=1){print $i}}' > field_name.txt
  tail -1 assemblies.csv | awk 'BEGIN {FS=",";}{for(i=1;i<=NF;i+=1){print $i}}' > field_value.txt
  paste field_name.txt field_value.txt | column -s $'\t' -t
  ```

* [More transrate metrics description](http://hibberdlab.com/transrate/metrics.html)
