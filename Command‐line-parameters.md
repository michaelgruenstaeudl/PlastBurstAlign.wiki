PlastBurstAlign is exclusively operated through the command line. You can invoke PlastBurstAlign with either `plastburstalign` or `python -m plastburstalign`; both forms accept the same command-line options.

### Selection modes

| Mode | Regions |
|------|---------|
| `cds` | Coding sequences |
| `int` | Introns |
| `igs` | Intergenic spacers |
| `rna` | Annotated tRNAs, rRNAs, or both, aligned as nucleotide sequences |

### Command-line parameters

| Option | Description | Example |
|--------|-------------|---------|
| `-h`, `--help` | Show command-line help | `plastburstalign --help` |
| `-i`, `--inpd` | Input directory containing GenBank files | `-i infolder` |
| `-o`, `--outd` | Output directory | `-o outfolder` |
| `-s`, `--selectmode` | Region type to extract (`cds`, `int`, `igs`, or `rna`) | `-s cds` |
| `-a`, `--alignmenttool` | Alignment program (`mafft`, `muscle`, or `clustal`). Defaults to MAFFT. | `-a mafft` |
| `--alignmenttoolpath` | Path to the alignment executable when it is unavailable on `PATH` | `--alignmenttoolpath /path/to/mafft` |
| `--alignmentcommand`, `--alignmentcmd` | Custom alignment command template supporting `%INPUT%`, `%OUTPUT%`, and `%THREADS%` | `--alignmentcmd "mafft --thread %THREADS% %INPUT% > %OUTPUT%"` |
| `-f`, `--fileext` | Input file extension. Defaults to `.gb`. | `-f .gbk` |
| `-l`, `--minseqlength` | Minimum region length in base pairs. `-l 9` excludes regions shorter than 9 bp. | `-l 9` |
| `-t`, `--minnumtaxa` | Minimum taxon representation, given as an integer count or a floating-point proportion greater than 0 and at most 1.0. `-t 5` requires at least five taxa, and `-t 0.1` requires at least 10% of taxa. | `-t 5` or `-t 0.1` |
| `-n`, `--numthreads` | CPU thread count for parallel processing, including concurrent marker alignments. Accepts an integer or `auto` and defaults to `auto`. | `-n 8` |
| `-r`, `--order` | Order region alignments by genomic position (`seq`) or alphabetically (`alpha`) | `-r alpha` |
| `-c`, `--concat` | Write a concatenation of successful alignments | `-c` |
| `-e`, `--exclcds` | Exclude features by gene name | `-e rbcL matK` |
| `-x`, `--exclreg` | Exclude specific regions by exact match to their standardized names. Use `--exclcds` to exclude genes in `cds` mode. | `-x psbA-trnH` |
| `--trna` | Include tRNAs in RNA mode. Disabled by default. | `--trna` |
| `--rrna` | Include rRNAs in RNA mode. Disabled by default. | `--rrna` |
| `-v`, `--verbose` | Enable verbose logging | `-v` |
| `--config` | Load run parameters from a YAML file | `--config config.yaml` |

### Excluding features before alignment

Use the exclusion options to omit features with known or suspected annotation errors before multiple sequence alignment. `--exclreg` (function `exclude_region`) removes individual regions whose standardized names exactly match the supplied names. `--exclcds` (function `exclude_fullcds`) targets genes by name and covers the specified genes, their introns, and immediately adjacent intergenic spacers.

### Selecting RNA types

For CLI runs with `-s rna`, pass `--trna`, `--rrna`, or both. Both switches default to disabled, and their CLI values take precedence over the corresponding YAML settings. In the Python API, `include_trna` and `include_rrna` both default to `False`. Set at least one to `True` when using RNA mode. These settings affect RNA mode only.

```bash
# tRNAs and rRNAs
plastburstalign -i infolder -o Output_RNA -s rna --trna --rrna -a mafft

# tRNAs only
plastburstalign -i infolder -o Output_tRNA -s rna --trna -a mafft

# rRNAs only
plastburstalign -i infolder -o Output_rRNA -s rna --rrna -a mafft
```

### Parallel processing and alignment software threads

Use `-n` or the corresponding YAML setting to control how many marker alignments PlastBurstAlign can run concurrently. The default is `auto`. Threads within an individual marker alignment depend on the selected alignment software's multithreading support and configuration. For MAFFT, set the per-alignment thread count with MAFFT's `--thread` argument in the alignment software configuration. PlastBurstAlign's default MAFFT configuration uses one thread per alignment.

### YAML configuration and help

Pass `--config config.yaml` to load run parameters from a YAML file. This is useful when specifying an alignment software beyond the built-in MAFFT, MUSCLE, and Clustal options. The [GitHub repository](https://github.com/michaelgruenstaeudl/PlastBurstAlign) contains an example `config.yaml` with keys such as `in_dir`, `out_dir`, `select_mode`, and `alignment_tool`.

### Getting help on command-line parameters

Run `plastburstalign --help` or `python -m plastburstalign --help` for the full option list.

### Example

The following command extracts and aligns coding sequences from all GenBank records in `infolder` using alignment software MAFFT. It uses eight CPU threads for parallel processing, retains regions at least 9 bp long and present in at least 10% of taxa, and writes the results to `outfolder`.

```bash
plastburstalign -i infolder -o outfolder -s cds -a mafft -l 9 -t 0.1 -n 8
```