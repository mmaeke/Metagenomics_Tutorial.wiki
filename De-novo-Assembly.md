An assembly is a set of sequences which best approximate the original sequenced material. When doing your de novo assembly the program you use looks for overlapping regions on your reads to create longer contigs. From these contigs scaffolds are build. Mostly de Bruijn graphs are used to get the best possible sequence based on kmers. 

The program we will be using here is [Megahit](https://github.com/voutcn/megahit). This program assembles large and complex metagenomic data using de Bruijn graphs.

For further bin targeted reassemblies we will be using [SPAdes](https://github.com/ablab/spades).