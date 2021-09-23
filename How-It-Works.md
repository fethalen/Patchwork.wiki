### Motivation

Most large-scale phylogenetic studies to date are using a "genome reduction" sequencing technique such as transcriptome sequencing or target enrichment. Unfortunately, transcriptomics requires a large amount of fresh material such that most specimen would have to be collected anew. Most research collection preserve their species in ethanol, thus deeming them unusable for such approach. Likewise, target capture approaches require baits to be designed, something which gets increasingly difficult as the distance between the organisms of interest increases. Furthermore, any subsequent study would have to utilize the same markers, and the data that is produces has little use outside of phylogenetic studies.

Although potentially useful in a wide variety of applications, Patchwork was designed to find and retrieve protein-coding genes from assemblies. More specifically, we wanted to overcome the problems typically associated with assemblies resulting from low-coverage whole-genome sequencing (LC-WCS) approaches. Because of the fragmented nature of such approach, the target gene may be located on different regions of a contig or spread across two or more contigs. Therefore, the obtained regions are sliced and merged in such a way that none of the hits are overlapping for each sequence that you put in, you obtain one, continuous and homologous sequence that could be used in a phylogenomic application.

### Overview

Here is how it works, step-by-step:

1. Align assembled contigs to target proteins, using DIAMOND BLASTX
2. Realign overlapping intervals to select the best candidate
3. Merge overlapping intervals based on the scores of these alignments
4. Remove putative introns based on length, GC-content, presence of stop codons, etc.
5. Concatenate “exons” into one single, continuous sequence 

The resulting protein sequences could then be directly used in a phylogenomic 

### Graphical Overview

![Graphical Overview](https://github.com/fethalen/patchwork/blob/main/overview.png?raw=true)