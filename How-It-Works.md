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