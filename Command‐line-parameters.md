The installed `plastburstalign` command and `python -m plastburstalign` accept the same options. From the repository root, an example run is:

```bash
plastburstalign -i Input_dataset -o Output_CDS -s cds -a mafft
# equivalently:
python -m plastburstalign -i Input_dataset -o Output_CDS -s cds -a mafft
```

### Selection modes

| Mode | Regions |
|------|---------|
| `cds` | Coding sequences |
| `int` | Introns |
| `igs` | Intergenic spacers |
| `rna` | Annotated tRNAs and rRNAs, aligned as nucleotides |

### Command-line parameters

| Option | Description | Example |
|--------|-------------|---------|
| `-h`, `--help` | Show command-line help | `plastburstalign --help` |
| `-i`, `--inpd` | Input directory containing GenBank files | `-i Input_dataset` |
| `-o`, `--outd` | Output directory | `-o Output_CDS` |
| `-s`, `--selectmode` | Region type: `cds`, `int`, `igs`, or `rna` | `-s igs` |
| `-a`, `--alignmenttool` | Alignment program: `mafft`, `muscle`, or `clustal` (default: MAFFT) | `-a mafft` |
| `--alignmenttoolpath` | Alignment executable path when it is not on `PATH` | `--alignmenttoolpath /path/to/mafft` |
| `--alignmentcommand`, `--alignmentcmd` | Custom command template; supports `%INPUT%`, `%OUTPUT%`, and `%THREADS%` | `--alignmentcmd "mafft --thread %THREADS% %INPUT% > %OUTPUT%"` |
| `-f`, `--fileext` | Input file extension (default: `.gb`) | `-f .gbk` |
| `-l`, `--minseqlength` | Minimum region length in base pairs | `-l 9` |
| `-t`, `--minnumtaxa` | Minimum number of taxa, or relative frequency (`0 < value <= 1`) | `-t 0.1` |
| `-n`, `--numthreads` | Number of CPUs to use, or `auto` | `-n 8` |
| `-r`, `--order` | Alignment order: `seq` or `alpha` | `-r alpha` |
| `-c`, `--concat` | Write a concatenation of successful alignments | `-c` |
| `-e`, `--exclcds` | Genes to exclude, including related RNA regions and introns/intergenic spacers | `-e rbcL matK` |
| `-x`, `--exclreg` | Specific regions to exclude; use `--exclcds` for CDS mode | `-x psbA-trnH` |
| `--trna` | Include tRNAs in RNA mode (disabled by default in CLI) | `--trna` |
| `--rrna` | Include rRNAs in RNA mode (disabled by default in CLI) | `--rrna` |
| `-v`, `--verbose` | Enable verbose logging | `-v` |
| `--config` | YAML configuration file | `--config config.yaml` |

In CLI RNA mode, pass `--trna`, `--rrna`, or both; at least one is required. These switches default to disabled and override the corresponding YAML values. For example:

```bash
# tRNAs and rRNAs
plastburstalign -i Input_dataset -o Output_RNA -s rna --trna --rrna -a mafft
# tRNAs only
plastburstalign -i Input_dataset -o Output_tRNA -s rna --trna -a mafft
# rRNAs only
plastburstalign -i Input_dataset -o Output_rRNA -s rna --rrna -a mafft
```

### Help on command-line parameters

Run `plastburstalign --help` for the full option list. YAML configuration keys use the parameter names in `config.yaml`, such as `in_dir`, `out_dir`, `select_mode`, and `alignment_tool`.