After now doing some bin targeted reassemblies you retrieved high quality MAGs (hopefully). 

**How do you now identify these MAGs?**

For figuring out the phylogeny of your MAGs you can compare your sequences from the MAGs to other sequences. For this you can use either a 16S rRNA gene sequence or another conserved ribosomal protein or single-copy gene. You can compare your sequences to other sequences by using different approaches:

1. DNA-DNA hybridization (DDH) method

   DDH > 70% --> SAME species

   Just, for this approach you need to have isolates.

2. Average Nucleotide Identity (ANI)

   ANI > 95% --> SAME species

3. 16S rRNA gene identity

   identity > 98.7% --> SAME species


The easiest way to find out about the phylogeny of your MAG is to extract a 16S rRNA gene sequence and [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?LINK_LOC=blasthome&PAGE_TYPE=BlastSearch&PROGRAM=blastn) your sequence on NCBI. BLAST stands for **B**asic **L**ocal **A**lignment **S**earch **T**ool. Depending on what kind of sequence you have, you have different options there. What this program basically does is to compare your sequence with a database of sequences. (There is a hugh algorithm behind it but we won't go into more detail here.)
Unfortunately you sometimes lack this gene in your MAG. In that case you might then use marker genes from your MAGs to screen other databases. Another database working with the marker gene approach is [GTDB](https://gtdb.ecogenomic.org/).

From 16S rRNA genes or other protein sequences you can also build phylogeny trees. These are also always nice to look at in your Thesis or Paper. For this however we will need another tutorial.




