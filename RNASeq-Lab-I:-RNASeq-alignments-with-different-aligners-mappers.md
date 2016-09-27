## Software installation

### Set your python version to 2.7

```{php}
module load python/2.7.11
python -V ## this should output 'Python 2.7.11'
```

### Install anaconda

```{php}
cd ~
wget https://repo.continuum.io/archive/Anaconda2-4.1.1-Linux-x86_64.sh
bash Anaconda2-4.1.1-Linux-x86_64.sh ## accept or confirm all prompts during installation

## re-logon to newton to activate anaconda
conda ## you should expect to see the help document for conda if you have installed anaconda successfully

conda config --add channels bioconda ## add the bioconda channel: a repository of ~1500 bioinformatic packages.
```

### Install bioinformatic tools

```{php}
conda install star -y
conda install hisat2 -y
conda install rampmap -y
conda install samtools -y
conda install skewer -y
```

## Data preparation (from *Arabidopsis thaliana*)

### Set up data directory

```{php}
cd ~ 
mkdir RNASeq_lab_I
cd RNASeq_lab_I && mkdir 0_raw_data
```

### Reference genome

```{php}
cd ~/RNASeq_lab_I/0_raw_data
wget ftp://ftp.ensemblgenomes.org/pub/plants/release-28/fasta/arabidopsis_thaliana/dna/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa.gz
```

### Reference transcriptome

```{php}
cd ~/RNASeq_lab_I/0_raw_data
wget ftp://ftp.ensemblgenomes.org/pub/plants/release-28/fasta/arabidopsis_thaliana/cdna/Arabidopsis_thaliana.TAIR10.28.cdna.all.fa.gz
```

### Genome annotation

```{php}
cd ~/RNASeq_lab_I/0_raw_data
wget ftp://ftp.ensemblgenomes.org/pub/release-28/plants/gtf/arabidopsis_thaliana/Arabidopsis_thaliana.TAIR10.28.gtf.gz
gunzip *gz ## uncompress all .gz files in your current directory
```

### Raw reads

```{php}
cd ~/RNASeq_lab_I/0_raw_data
cp /data/home/mchen33/EPP622_2016_fall/rnaseq_labs_data.tar.gz
tar -xvzf rnaseq_labs_data.tar.gz 
```

```{csv}
experiment_accession_ID,run_accession_ID,treatments
DRX014494,DRR016125,wildtype plants under mock conditions
DRX014495,DRR016126,wildtype plants under ABA conditions
DRX014496,DRR016127,wildtype plants under saline stress conditions
DRX014497,DRR016128,wildtype plants under dehydration conditions
DRX014498,DRR016129,ros1-3 plants under mock conditions
DRX014499,DRR016130,ros1-3 plants under ABA conditions
DRX014500,DRR016131,ros1-3 plants under saline stress conditions
DRX014501,DRR016132,ros1-3 plants under dehydration conditions
DRX014502,DRR016133,dml2;3 (dd) plants under mock conditions
DRX014503,DRR016134,dml2;3 (dd) plants under ABA conditions
DRX014504,DRR016135,dml2;3 (dd) plants under saline stress conditions
DRX014505,DRR016136,dml2;3 (dd) plants under dehydration conditions
DRX014506,DRR016137,ros1dml2;3 (rdd) plants under mock conditions
DRX014507,DRR016138,ros1dml2;3 (rdd) plants under ABA conditions
DRX014508,DRR016139,ros1dml2;3 (rdd) plants under saline stress conditions
DRX014509,DRR016140,ros1dml2;3 (rdd) plants under dehydration conditions
```