### Working directories

Create some directories for our analysis

```
cd ~
mkdir RNASeq_lab_III
cd RNASeq_lab_III
mkdir raw_data
mkdir trinity_assembly
```

Get raw RNAseq data

```
cd raw_data
cp -r /lustre/haven/courses/EPP622-2018Fa/nsoltan1/RNASeq_lab_III/raw_data/DRR021342* .
```

Create soft links within the analysis directory

```
cd ../trinity_assembly/
ln -s ../raw_data/* .
```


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
qsub -I -A ACF-UTK0085 -q debug -l nodes=1
```
Run the assembler

```
/lustre/haven/courses/EPP622-2018Fa/Trinity-2.8.4/bin/Trinity \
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
cp -r /lustre/haven/courses/EPP622-2018Fa/nsoltan1/RNAseq_lab_III/trinity_assembly/trinity_out_dir ./  ## This copies trinity results
```

A quick one line command to check the number of seqeunces in the file

```
grep -c '^>' ./trinity_out_dir/Trinity.fasta
```

## Assessing quality of assembly with Transrate

```
cd ..
mkdir transrate && cd transrate
```
  
* Run the software
  
  ```
  source activate salmon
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
cd RNAseq_lab_III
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
/lustre/haven/courses/EPP622-2018Fa/busco-3.0.2/bin/run_busco -i Trinity.fasta -l proteobacteria_odb9 -m genome -o busco-results
```

```
cat run_busco-results/short_summary_busco-results.txt
```


