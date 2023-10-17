### About

Patchwork is an alignment-based program for retrieving and concatenating phylogenetic markers from whole-genome sequencing (WGS) data. The program searches the provided DNA query contigs against one or more amino acid reference sequences. Multiple, overlapping hits are merged to derive a single, continuous sequence for each provided reference sequence.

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

Alignment-based retrieval and concatenation of phylogenetic markers
from whole-genome sequencing data

optional arguments:
  --contigs PATH [PATH...]
                        Path to one or more sequences in FASTA format
  --reference PATH [PATH...]
                        A path to one or more sequences in FASTA
                        format. Additionally, you can also provide a
                        DIAMOND output file in tabular format (use
                        --search-results) or a DIAMOND or BLAST
                        database (use --database).
  --search-results PATH
                        Provide a DIAMOND output file in tabular
                        format. The first line of such files is
                        considered to be the header. Please adhere to
                        Patchwork's DIAMOND output format: 6 qseqid
                        sseqid pident length mismatch gapopen qstart
                        qend sstart send evalue bitscore qframe sseq
                        seq.
  --database PATH       Provide a subject DIAMOND or BLAST database to
                        search against.
  --output-dir PATH     Write output files to this directory (default:
                        "patchwork_output")
  --fasta-extension STRING
                        Filetype extension used for output FASTA files
                        (default: ".fas")
  --matrix NAME         Set scoring matrix
  --query-gencode NUMBER
                        The genetic code DIAMOND uses for translation
                        of query sequences. All allowed values can be
                        found on the NCBI website. The Standard Code
                        is used by default (type: Int64)
  --strand STRING       Set the query strand that DIAMOND uses for
                        alignments. Allowed values are: 'both',
                        'plus', and 'minus'. By default, both strands
                        are searched
  --min-orf NUMBER      DIAMOND ignores translated sequences with
                        smaller open reading frames. Default is:
                        disabled for sequences smaller than 30, 20 fro
                        sequences smaller than 100, and 40 otherwise.
                        Set to 1 to disable (type: Int64)
  --fast                Set DIAMOND sensitivity mode to 'fast'.
  --mid-sensitive       Set DIAMOND sensitivity mode to
                        'mid-sensitive'.
  --sensitive           Set DIAMOND sensitivity mode to 'sensitive'.
  --more-sensitive      Set DIAMOND sensitivity mode to
                        'more-sensitive'.
  --very-sensitive      Set DIAMOND sensitivity mode to
                        'very-sensitive'.
  --ultra-sensitive     Set DIAMOND sensitivity mode to
                        'ultra-sensitive'.
  --iterate [MODE...]   Set DIAMOND option --iterate. In version
                        2.0.12 or higher, you can optionally specify a
                        space-separated list of sensitivity modes to
                        iterate over. Allowed values are 'fast',
                        'mid-sensitive', 'sensitive',
                        'more-sensitive', 'very-sensitive',
                        'ultra-sensitive', 'default' and none
                        (default: ["PATCHWORK_OFF"])
  --frameshift NUMBER   Allow frameshift in DIAMOND and set frameshift
                        penalty. Without this option, frameshift is
                        disabled entirely (type: Int64)
  --evalue NUMBER       Only report DIAMOND hits with lower e-values
                        than the given value (type: Float64)
  --min-score NUMBER    Only report DIAMOND hits with bitscores >= the
                        given value. Overrides            the --evalue
                        option (type: Float64)
  --max-target-seqs NUMBER
                        The maximum number of subject sequences that
                        DIAMOND may report per query. Default is 25;
                        setting it to 0 will report all hits (type:
                        Int64)
  --top NUMBER          Discard DIAMOND hits outside the given
                        percentage range of the top alignment score.
                        This option overrides --max-target-seqs (type:
                        Int64)
  --max-hsps NUMBER     Maximum number of HSPs DIAMOND may report per
                        target sequence for each query. Default is
                        reporting only the highest-scoring HSP.
                        Setting this option to 0 will report all
                        alternative HSPs (type: Int64)
  --id PERCENTAGE       Discard DIAMOND hits with less sequence
                        identity than the given percentage (type:
                        Float64)
  --query-cover PERCENTAGE
                        Discard DIAMOND hits with less query cover
                        than the given percentage (type: Float64)
  --subject-cover PERCENTAGE
                        Discard DIAMOND hits with less subject cover
                        than the given percentage (type: Float64)
  --masking MODE        Set the DIAMOND mode for repeat masking. Note
                        that, contrary to DIAMOND default (tantan
                        masking enabled), Patchwork disables masking
                        by default (default: 0)! Set to 1 to enable
                        tantan masking, or to 2 to enable default
                        BLASTP SEG masking. Note that the latter
                        requires a DIAMOND version >= 2.0.12. (type:
                        Int64, default: 0)
  --len NUMBER          Discard DIAMOND hits shorter than the provided
                        length (type: Int64)
  --custom-matrix PATH  Use a custom scoring matrix
  --gapopen NUMBER      Set gap open penalty (positive integer) (type:
                        Int64)
  --gapextend NUMBER    Set gap extension penalty (positive integer)
                        (type: Int64)
  --retain-stops        Do not remove stop codons (`*`) in the output
                        sequences
  --retain-ambiguous    Do not remove ambiguous characters from the
                        output sequences
  --window-size NUMBER  For the sliding window alignment trimming
                        step, specifices the number of positions to
                        average across (default: 4) (type: Int64,
                        default: 4)
  --required-distance NUMBER
                        For the sliding window alignment trimming
                        step, specifies the average distance required
                        (default: -7.0) (type: Float64, default: -7.0)
  --threads NUMBER      Number of threads to utilize (default: all
                        available) (type: Int64, default: 16)
  --species-delimiter CHARACTER
                        Used to distinguish the OTU from the rest in
                        sequence IDs (type: Char, default: '@')
  --no-trimming         Do not perform sliding window-based trimming
                        of alignments
  --no-plots            Save time by skipping plots
  --wrap-column NUMBER  Wrap output sequences at this column number
                        (default: no wrap) (type: Int64, default: 0)
  --overwrite           Overwrite output from previous runs without
                        warning
  --version             show version information and exit
  -h, --help            show this help message and exit
```