While sequencing one cannot sequence a whole chromosome. Therefore it has to be sequenced in many small reads, which contain parts of a DNA sequence. As I mentioned before, our job is now to bring the puzzle back together. And this is what we try to do with our assembly. The assembly will provide us with longer genetic information by making contigs from reads and scaffolds from contigs.

However, we now have to find the pieces, which fit together. Our pieces are called kmers. A kmer is a subsequence of the length *k*, so let's say k=3, in this case a kmer could look like this: ATG. Another possibility: k=6, this could then look like this: TAAATG. There have been heuristic kmer-approaches using Hamiltonian paths (not going into too much detail here), but they weren't really working. Kmers were used as vertexes and the goal was to connect kmer1 with kmer2 with kmer3 and so on, so that each of this kmers was used only once in a sequence. 

TAATTGCATG
TAA --> A**AT** --> **AT**G --> TGC --> GCA --> CAT --> ATG

This could be a possible path, but you might have already seen:

TAA --> A**AT** --> ATG --> TGC --> GCA --> CAT --> **AT**G

there is also another possibility. So, at most of the vertexes, there are also other options to continue to the next. 

A new idea was coming from Nicolaas Govert de Bruijn, a durch Mathematician. He proposed to construct a graph where every k-mer corresponds to an edge rather than a vertex, and where each k-universal srtring corresponds to an Eulerian path. (So, a path where the edges and not the vertexes are visited only once) Sounds complicated, but let's just have a quick look at it.

We now use the kmers not as the vertexes anymore but edges.

That means: an assembly is a set of sequences which best approximate the original sequenced material. When doing your de novo assembly the program you use looks for overlapping regions on your reads to create longer contigs. From these contigs scaffolds are build. Mostly de Bruijn graphs are used to get the best possible sequence based on kmers. 

The program we will be using here is [Megahit](https://github.com/voutcn/megahit). This program assembles large and complex metagenomic data using de Bruijn graphs. 

For further bin targeted reassemblies we will be using [SPAdes](https://github.com/ablab/spades). SPAdes is using iterative assemblies over kmers of increasing lengths and uses the "knowledge" of assemblies with smaller kmers (which are easier to compute) to optimize assemlies with larger kmers.

In the end you might as well visualize your assembly using the program [BANDAGE](https://github.com/rwick/bandage) (**B**ioinformatic **A**pplication for **N**avigating **d**e novo **A**ssembly **G**raphs **E**asily).

Source:NGS Tutorial MarMic