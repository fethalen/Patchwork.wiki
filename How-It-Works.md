### Background

Although potentially useful in a wide variety of applications, Patchwork was designed to identify protein-coding genes from an assembled genome. More specifically, we wanted to overcome the problems typically associated with assemblies resulting from low-coverage whole-genome sequencing (LC-WCS) approaches. Because of the fragmented nature of such approach, the target gene may be located on different regions of a contig or spread across two or more contigs. Therefore, the obtained regions are sliced and merged in such a way that none of the hits are overlapping for each sequence that you put in, you obtain one, continuous and homologous sequence that could be used in a phylogenomic application.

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