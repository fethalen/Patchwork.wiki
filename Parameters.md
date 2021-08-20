### Input/output options

| **Command** | **Description** |                                         
|----|----|
| `--contigs PATH` | Path to one or more nucleotide sequences in FASTA format (_required_). |
| `--reference PATH` | Either (1) a path to one or more sequences in FASTA format or (2) a subject database (use `--database` for the latter; _required_). |
| `--database` | When specified, `--reference` points to a DIAMOND or a BLAST database |
| `--output-dir PATH` | Write output files to `PATH` (default path: `patchwork_output`) |

### Alignment options

| **Command** | **Description** |                                         
|----|----|
| `--diamond-flags LIST` | A list of flags used by DIAMOND |
| `--matrix NAME` | Set the substitution matrix to `NAME` (default: BLOSUM62) |
| `--custom-matrix PATH` | Set substitution matrix to the custom matrix in `PATH` |
| `--gapopen NUMBER` | Set the gap open penalty to `NUMBER` (where `NUMBER` is a positive integer) |
| `--gapextend NUMBER` | Set the gap extension penalty to `NUMBER` (where `NUMBER` is a positive integer) |

#### Setting the `--diamond-flags` parameter

The provided list should be a Julia vector where each parameter and it's desired value is separated
by a comma (`,`). These DIAMOND parameters used by default:

```
["--evalue", 0.001, "--frameshift", 15, "--threads", "--ultra-sensitive", Sys.CPU_THREADS]
```

There are some things to keep in mind when constructing such a list on your own:

1. The default values are overwritten when this flag is set
2. `--threads`, `--query`, `--db`, `--outfmt`, and `--out` are all utilized by Patchwork and are thus forbidden
3. Similarly, you may not change the BLAST algorithm that is used

#### Choosing a substitution matrix

The following substitution matrices are available (BLOSUM62 is the default option).

| Matrix   | Supported values for (gap open)/(gap extend) | Default gap penalties |
| :------- | :------------------------------------------- | :-------------------- |
| BLOSUM45 | (10-13)/3; (12-16)/2; (16-19)/1              | 14/2                  |
| BLOSUM50 | (9-13)/3; (12-16)/2; (15-19)/1               | 13/2                  |
| BLOSUM62 | (6-11)/2; (9-13)/1                           | 11/1                  |
| BLOSUM80 | (6-9)/2; 13/2; 25/2; (9-11)/1                | 10/1                  |
| BLOSUM90 | (6-9)/2; (9-11)/1                            | 10/1                  |
| PAM250   | (11-15)/3; (13-17)/2; (17-21)/1              | 14/2                  |
| PAM70    | (6-8)/2; (9-11)/1                            | 10/1                  |
| PAM30    | (5-7)/2; (8-10)/1                            | 9/1                   |

#### Using a custom substitution matrix

If you decide to use a custom matrix, it should adhere to the format used by
[DIAMOND](https://github.com/bbuchfink/diamond/wiki/3.-Command-line-options) and 
[BioAlignments](https://biojulia.net/BioAlignments.jl/dev/pairalign/#Substitution-matrix-types-1).
Down below is an example of what such a Matrix could look like:

```
#  Matrix made by matblas from blosum62.iij
#  BLOSUM Clustered Scoring Matrix in 1/2 Bit Units
#  Blocks Database = /data/blocks_5.0/blocks.dat
#  Cluster Percentage: >= 62
#  Entropy =   0.6979, Expected =  -0.5209
   A  R  N  D  C  Q  E  G  H  I  L  K  M  F  P  S  T  W  Y  V  B  Z  X
A  4 -1 -2 -2  0 -1 -1  0 -2 -1 -1 -1 -1 -2 -1  1  0 -3 -2  0 -2 -1  0
R -1  5  0 -2 -3  1  0 -2  0 -3 -2  2 -1 -3 -2 -1 -1 -3 -2 -3 -1  0 -1
N -2  0  6  1 -3  0  0  0  1 -3 -3  0 -2 -3 -2  1  0 -4 -2 -3  3  0 -1
D -2 -2  1  6 -3  0  2 -1 -1 -3 -4 -1 -3 -3 -1  0 -1 -4 -3 -3  4  1 -1
C  0 -3 -3 -3  9 -3 -4 -3 -3 -1 -1 -3 -1 -2 -3 -1 -1 -2 -2 -1 -3 -3 -2
Q -1  1  0  0 -3  5  2 -2  0 -3 -2  1  0 -3 -1  0 -1 -2 -1 -2  0  3 -1
E -1  0  0  2 -4  2  5 -2  0 -3 -3  1 -2 -3 -1  0 -1 -3 -2 -2  1  4 -1
G  0 -2  0 -1 -3 -2 -2  6 -2 -4 -4 -2 -3 -3 -2  0 -2 -2 -3 -3 -1 -2 -1
H -2  0  1 -1 -3  0  0 -2  8 -3 -3 -1 -2 -1 -2 -1 -2 -2  2 -3  0  0 -1
I -1 -3 -3 -3 -1 -3 -3 -4 -3  4  2 -3  1  0 -3 -2 -1 -3 -1  3 -3 -3 -1
L -1 -2 -3 -4 -1 -2 -3 -4 -3  2  4 -2  2  0 -3 -2 -1 -2 -1  1 -4 -3 -1
K -1  2  0 -1 -3  1  1 -2 -1 -3 -2  5 -1 -3 -1  0 -1 -3 -2 -2  0  1 -1
M -1 -1 -2 -3 -1  0 -2 -3 -2  1  2 -1  5  0 -2 -1 -1 -1 -1  1 -3 -1 -1
F -2 -3 -3 -3 -2 -3 -3 -3 -1  0  0 -3  0  6 -4 -2 -2  1  3 -1 -3 -3 -1
P -1 -2 -2 -1 -3 -1 -1 -2 -2 -3 -3 -1 -2 -4  7 -1 -1 -4 -3 -2 -2 -1 -2
S  1 -1  1  0 -1  0  0  0 -1 -2 -2  0 -1 -2 -1  4  1 -3 -2 -2  0  0  0
T  0 -1  0 -1 -1 -1 -1 -2 -2 -1 -1 -1 -1 -2 -1  1  5 -2 -2  0 -1 -1  0
W -3 -3 -4 -4 -2 -2 -3 -2 -2 -3 -2 -3 -1  1 -4 -3 -2 11  2 -3 -4 -3 -2
Y -2 -2 -2 -3 -2 -1 -2 -3  2 -1 -1 -2 -1  3 -3 -2 -2  2  7 -1 -3 -2 -1
V  0 -3 -3 -3 -1 -2 -2 -3 -3  3  1 -2  1 -1 -2 -2  0 -3 -1  4 -3 -2 -1
B -2 -1  3  4 -3  0  1 -1  0 -3 -4  0 -3 -3 -2  0 -1 -4 -3 -3  4  1 -1
Z -1  0  0  1 -3  3  4 -2  0 -3 -3  1 -1 -3 -1  0 -1 -3 -2 -2  1  4 -1
X  0 -1 -1 -1 -2 -1 -1 -1 -1 -1 -1 -1 -1 -1 -2  0  0 -2 -1 -1 -1 -1 -1
```
        "--seq-type"
            help = "Type of input alignments (nucleotide/aminoacid; default: autodetect)"
            default = "autodetect"
            arg_type = String
            metavar = "NAME"
        "--species-delimiter"
            help = "Used to separate the species name from the rest of the identifier in
                    FASTA records (default: @)"
            default = '@'
            arg_type = Char
            metavar = "CHARACTER"
        "--threads"
            help = "Number of threads to utilize (default: all available)"
            default = Sys.CPU_THREADS
            arg_type = Int64
            metavar = "NUMBER"
        "--wrap-column"
            help = "Wrap output sequences at this column number (default: no wrap)"
            default = 0
            arg_type = Int64
            metavar = "NUMBER"