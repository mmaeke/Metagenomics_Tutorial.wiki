A metagenomic analysis consists of various steps. Below you can find a general workflow, but I will also summarize it briefly for you:

1. Your sample hast to be filtered and DNA needs to be extracted. (Field work)

2. Extracted DNA is then sent away for sequencing. Further library preparations are done and sequencing is performed. If you would like to understand the sequencing procedure you can have a look at this [Video](https://www.youtube.com/watch?v=fCd6B5HRaZ8), which shows you the Illumina sequencing by synthesis. (Wet Lab)

3. After sequencing you will receive your reads. Your reads are small gene fragments from all the genomes present in your environment. 

   Steps 1-3 were done before. They might be also interesting to look at but are not of major interest for us at this point. We are now coming to the actual bioinformatic analyses, which will be the main part of your work.


4. To analyze metagenomes several steps are required:
   - Quality check and trimming
   - Assembly
   - Binning
   - Annotation

    Basically, you have many puzzles mixed together and now your goal is to tell those puzzles apart by finding those pieces belonging together. Then, further characteristics will help you to sort the different puzzles and make more sense out of every one of them. This clustering is then called binning.

    To further improve the quality and completeness of your metagenomic reads you can perform bin targeted reassemblies. This means you use your retrieved bins and map these back to the assembly. This might fill gaps and lengthen sequences. 

<p align="center">
  <img height="500" src="https://github.com/mmaeke/Metagenomics_Tutorial/blob/master/Images/Metagenomics%20Workflow.png" />
</p>






