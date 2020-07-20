## Optional: Coverage, Diversity and similarity of metagenomic samples

- [Nonpareil](http://enve-omics.ce.gatech.edu/nonpareil/): a redundancy-based approach to assess the level of coverage in metagenomic datasets
- [Mash](): R (vegan), Pairwise distances, ordination plots 



## Optional: Abundance estimation of different taxonomic levels within your reads
### Kraken2/Bracken


## Optional: Reference guided assembly

## De novo Assembly
An assembly is a set of sequences which best approximate the original sequenced material. When doing your de novo assembly the program you use looks for overlapping regions on your reads to create longer contigs. From these contigs scaffolds are build. Mostly de Bruijn graphs are used to get the best possible sequence based on kmers. 
### Megahit



## Readmapping
Is used to generate statistics of your assembly.
### Bowtie2

## Binning
### Anvi'o

After binning you can use CheckM to get your Bin statistics.

## Bin targeted reassemblies
To improve your assembly you can map your retrieved bin back to your reads.
### Spades



## Quality check and filtering

## First abundance estimation of Metagenomic reads
### using Kraken2 and Bracken

Building a Kraken database (SILVA138, GTDB, NCBI etc.)

``Kraken2-build --db NAME -special silva``

Bracken build to build a Bracken database with read length of the reads

``bracken-build -d ../../DB/Kraken2/SILVA138_db_k2/ -t 4 -l 150``

Kraken classification

``kraken2 --db ../../DB/Kraken2/SILVA138_db_k2/ --threads 4 --output Hel0_out --report report_Hel0 --paired --classified-out cseqs#.fq ../../Metagenomes/Hel_0/final_pure_reads_1.fastq ../../Metagenomes/Hel_0/final_pure_reads_2.fastq``