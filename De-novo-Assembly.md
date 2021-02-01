Most sequencing methods rely on sequencing a library of genome fragments. While sequencing one does not sequence a whole chromosome but many small reads, which contain parts of a DNA sequence. Coming back to the puzzle analogy this means you are now at the step that you have this big pile (metagenome) of puzzles (single genomes within your metagenome) in front of you. Now you try to collect the pieces (reads) belonging to the same puzzle (genomes), to complete the single puzzles. And this is what you will try to do with your assembly. The assembly will provide you with longer genetic information by making contigs from reads and scaffolds from contigs.

However, you now have to find the pieces, which fit together. The pieces are called kmers. A kmer is a subsequence of the length *k*, so let's say k=3, in this case a kmer could look like this: ATG. Another possibility: k=6, this could then look like this: TAAATG. 

There have been heuristic kmer-approaches using Hamiltonian paths (not going into too much detail here), but they weren't really working. Kmers were used as vertexes and the goal was to connect kmer1 with kmer2 with kmer3 and so on, so that each of this kmers was used only once in a sequence. 

![Hamiltonian path](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/Hamiltonian%20path.png)

This could be a possible path, but you might have already seen:

![Hamiltonian2](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/Hamiltonian2.png)

there are also other possibilities. So, at most of the vertexes, there are also other options to continue to the next and this makes computation kind of impossible. 

A new idea was coming from Nicolaas Govert de Bruijn, a dutch Mathematician. He proposed to construct a graph where every k-mer corresponds to an edge rather than a vertex, and where each k-universal srtring corresponds to an Eulerian path. (So, a path where the edges and not the vertexes are visited only once) Sounds complicated, but let's just have a quick look at it.

You now use kmers not as vertexes but as edges.

![Eulerian1a](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/Eulerian1a.png)

![Eulerian1b](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/Eulerian1b.png)

If you are calculating your sequence with 3-mers, you then would use 2-mers as vertices, with one 2-mer being the Prefix of a 3-mer and one 2-mer being the Sufix of a 3-mer (e.g. 3-mer=TAA, then TA is the prefix and AA the sufix).

![Eulerian2b](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/Eulerian2b.jpg)

The next step is to build De Bruijn graphs, starting at a linear sequence. Identical vertices are joined until you end with the actual de Bruijn graph.

![DeBruijn1](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn1.png)

![DeBruijn1a](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn1a.png)

![DeBruijngraph2](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijngraph2.png)

![DeBruij3](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn3.png)

![DeBruijn4](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn4.png)

![DeBruijn5](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn5.png)

![DeBruijn6](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn6.png)

![DeBruijn7](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn7.png)

![DeBruijn8](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn8.png)

![DeBruijn9](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn9.png)

When looking at the actual de Bruijn graph you can see, that there are actually multiple Eulerian paths.

![DeBruijn10](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijn10.png) 

When doing your de novo assembly the program you use looks for overlapping regions on your reads to create contigs. These contigs then build different Eulerian paths. These contigs are further combined to build scaffolds. 

![DeBruijnContig](https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/DeBruijnContig.png)

For understanding: What assemblers are doing is basically combining a set of sequences which best approximate the original sequenced material.

The program you will be using for your de novo assembly is [Megahit](https://github.com/voutcn/megahit). This program assembles large and complex metagenomic data using de Bruijn graphs. 

You might as well visualize your assembly using the program [BANDAGE](https://github.com/rwick/bandage) (**B**ioinformatic **A**pplication for **N**avigating **d**e novo **A**ssembly **G**raphs **E**asily). This gives you an overview of connected contigs within your assembly.

For further bin targeted reassemblies you will be using [SPAdes](https://github.com/ablab/spades). SPAdes is using iterative assemblies over kmers of increasing lengths and uses the "knowledge" of assemblies with smaller kmers (which are easier to compute) to optimize assemlies with larger kmers.

As you can imagine it is pretty easy to assemble a metagenome if you only have few taxa within. The more taxa are present in a metagenome, the more complex the assembly becomes. Further, closely related taxa, i.e. strain-level variation, complicate the assembly even more. With high complexity metagenomes and high strain-level variation you might observe chimeric contigs. These are contigs  combining sequences from more than one genome. Such chimeric contigs are formed when short sequence reads from two different genomes are incorrectly assembled into one contig due to a short region of similar sequence.
Also, polymorphism (i. e. little sequence variations) within divergent reads from the same genomic region might obscure your assembly. The same regions are then recognized as different loci.

To recover statistics of your assembly you can map your reads back to it. By this you will get information on how much of the assembly is covered by its reads in the sample.


Reference: NGS Tutorial MarMic