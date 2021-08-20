### Input/output options

| **Command** | **Description** |                                         
|----|----|
| `--contigs PATH` | Path to one or more nucleotide sequences in FASTA format (_required_). |
| `--reference PATH` | Either (1) a path to one or more sequences in FASTA format or (2) a subject database (use `--database` for the latter; _required_). |
| `--database` | The path provided `--reference` points to a database |
| `--output-dir DIRECTORY` | Write output files to `DIRECTORY` (default: `patchwork_output`) |

--database"
            help = "When specified, \"--reference\" points to a DIAMOND/BLAST database"
            arg_type = Bool
            action = :store_true
        "--diamond-flags"
            help = "Flags sent to DIAMOND"
            arg_type = Vector
            default = DIAMONDFLAGS
            metavar = "LIST"
        "--matrix"
            help = "Set scoring matrix"
            arg_type = String
            default = "BLOSUM62"
            metavar = "NAME"
        "--custom-matrix"
            help = "Use a custom scoring matrix"
            arg_type = String
            default = "BLOSUM62"
            metavar = "PATH"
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