> Note: Patchwork and the Patchwork wiki are both in the construction stage 🚧.

Welcome to the documentation for Patchwork. Use the sidebar to navigate to the section your interested in.

### Description

Patchwork is an alignment-based program for retrieving and concatenating phylogenetic markers from whole-genome sequencing (WGS) data. The program searches the provided DNA query contigs against one or more amino acid reference sequences. Multiple, overlapping hits are merged to derive a single, continuous sequence for each reference sequence.

### Synopsis

```
usage: Patchwork.jl --contigs PATH [PATH...]
                    --reference PATH [PATH...] [--output-dir PATH]
                    [--diamond-flags LIST] [--makedb-flags LIST]
                    [--matrix NAME] [--custom-matrix PATH]
                    [--gapopen NUMBER] [--gapextend NUMBER]
                    [--threads NUMBER] [--species-delimiter CHARACTER]
                    [--wrap-column NUMBER] [--overwrite] [--version]
                    [-h]
```