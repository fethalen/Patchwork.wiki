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
| `--custom-matrix ` | Set a custom substitution matrix |

        "--gapopen"
            help = "Set gap open penalty (positive integer)"
            arg_type = Int64
            default = 11
            metavar = "NUMBER"
        "--gapextend"
            help = "Set gap extension penalty (positive integer)"
            arg_type = Int64
            default = 1
            metavar = "NUMBER"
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