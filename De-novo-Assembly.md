While sequencing one cannot sequence a whole chromosome. Therefore it has to be sequenced in many small reads, which contain parts of a DNA sequence. As I mentioned before, our job is now to bring the puzzle back together. And this is what we try to do with our assembly. (Explanation de bruijn etc) However, we now have to find the pieces, which fit together. Our pieces are calles kmers.

That means: an assembly is a set of sequences which best approximate the original sequenced material. When doing your de novo assembly the program you use looks for overlapping regions on your reads to create longer contigs. From these contigs scaffolds are build. Mostly de Bruijn graphs are used to get the best possible sequence based on kmers. 

The program we will be using here is [Megahit](https://github.com/voutcn/megahit). This program assembles large and complex metagenomic data using de Bruijn graphs.

For further bin targeted reassemblies we will be using [SPAdes](https://github.com/ablab/spades).