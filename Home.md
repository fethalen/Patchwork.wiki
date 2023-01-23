> Note: Patchwork and the Patchwork Wiki are both in the construction stage 🚧.

Welcome to the documentation for Patchwork. Use the sidebar to navigate to the section your interested in.

### Description

Patchwork is an alignment-based program for retrieving and concatenating phylogenetic markers from whole-genome sequencing (WGS) data. The program searches the provided DNA query contigs against one or more amino acid reference sequences. Multiple, overlapping hits are merged to derive a single, continuous sequence for each reference sequence.

### Synopsis

```
usage: Patchwork.jl [--contigs PATH [PATH...]]
                    --reference PATH [PATH...] [--search-results PATH]
                    [--database PATH] [--output-dir PATH]
                    [--fasta-extension STRING] [--matrix NAME]
                    [--query-gencode NUMBER] [--strand STRING]
                    [--min-orf NUMBER] [--fast] [--mid-sensitive]
                    [--sensitive] [--more-sensitive]
                    [--very-sensitive] [--ultra-sensitive]
                    [--iterate [MODE...]] [--frameshift NUMBER]
                    [--evalue NUMBER] [--min-score NUMBER]
                    [--max-target-seqs NUMBER] [--top NUMBER]
                    [--max-hsps NUMBER] [--id PERCENTAGE]
                    [--query-cover PERCENTAGE]
                    [--subject-cover PERCENTAGE] [--masking MODE]
                    [--len NUMBER] [--custom-matrix PATH]
                    [--gapopen NUMBER] [--gapextend NUMBER]
                    [--retain-stops] [--retain-ambiguous]
                    [--window-size NUMBER]
                    [--required-distance NUMBER] [--threads NUMBER]
                    [--species-delimiter CHARACTER] [--no-trimming]
                    [--no-plots] [--wrap-column NUMBER] [--overwrite]
                    [--version] [-h]
```