After opening the IGV software, follow steps below:

### Load reference genome

Genomes -> Load Genome from File -> Arabidopsis_thaliana.TAIR10.28.dna.genome.fa

### Create sorted gtf file

Tools -> Run igvtools -> change command section to `sort` -> browse your annotation file and select Arabidopsis_thaliana.TAIR10.28.gtf -> Run -> close the window

### Load sorted gtf file

File -> Load from File -> Arabidopsis_thaliana.TAIR10.28.sorted.gtf

  * If a window appeared, click on `Go`

### Load bam file

File -> Load from File -> DRR016140_Aligned.sortedByCoord.out.bam

### Visualize the alignment

Choose one of the chromosomes, let's say chromosome 5, then zoom in by the `+` button in the upper right corner





