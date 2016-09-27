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
### Reference genome

```{php}
ftp://ftp.ensemblgenomes.org/pub/plants/release-28/fasta/arabidopsis_thaliana/dna/Arabidopsis_thaliana.TAIR10.28.dna.genome.fa.gz
```

### Reference transcriptome

```{php}
ftp://ftp.ensemblgenomes.org/pub/plants/release-28/fasta/arabidopsis_thaliana/cdna/Arabidopsis_thaliana.TAIR10.28.cdna.all.fa.gz
```

### Genome annotation

```{php}
ftp://ftp.ensemblgenomes.org/pub/release-28/plants/gtf/arabidopsis_thaliana/Arabidopsis_thaliana.TAIR10.28.gtf.gz
```

### Raw reads

```{php}

```