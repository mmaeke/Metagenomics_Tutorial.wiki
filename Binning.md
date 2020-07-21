Binning means to tell your sequences apart. We are now looking at different characteristics of the contigs/scaffolds and this will help to figure out which of the contigs/scaffolds are belonging to the same population. 

There are many different binning algorithms. What all of them do is cluster different bins.

One of the characteristics these binning programs use is **Coverage**. One thing coverage tells us is how abundant a population might be. The higher the coverage, the more abundant the population. But coverage also helps us to distinguish between populations. Contigs with similar coverage probably derive from the same population. 

Further you can distinguish bewtween different populations by their **GC** content. Different populations are likely to have a different GC content. 

**Tetranucleotide frequencies**, **kmer frequencies**, **nucleotide composition** and other characteristics are further used to distinguish between different bins. 

This step will be done by our binning program. We will be using [Anvi'o](http://merenlab.org/software/anvio/) in the first place. Within this workflow [CONCOCT](https://github.com/BinPro/CONCOCT) is used for binning. To compare the binning we will also use [Metabat2](https://bitbucket.org/berkeleylab/metabat/src/master/).

After binning we will need to call some bin statistics, some we will already get from Anvi'o but there are also other programs like [CheckM](https://ecogenomics.github.io/CheckM/).

For basic statistics we will be looking at are the completeness (presence or absence of single-copy genes) and contamination (number of copies of single-copy genes). Single-copy genes are 'essential' genes and account typically for less than 10% of all genes present in a single genome. Their function is related to central metabolsim processes or core genes. Further, different sets of proteins are used to assess completeness and contamination. Other statistics are Genome size, strain heterogeneity, the number of contigs or scaffolds and N50 values.

