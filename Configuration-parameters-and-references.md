# HIV-64148 parameters

## Required parameters

### Required for all runs

#### `-i` / `--input` \<FASTQ file\>

Input file in FASTQ format.

The quality of the input is expected to be pre-processed \(i.e. base quality filter, trimming\) by a user prior to entering the pipeline.

We recommend using tools like [LongQC](https://github.com/yfukasawa/LongQC) or [NanoPack](https://github.com/wdecoster/nanopack) for this purpose.

#### `-o` / `--output_dir` \<Path to a Directory\>

Path to a directory which will be automatically created where the output will be written to.

The output will be structured in directories as follow.

```ascii
${output_directory}/
├─ NanoPlot_QC/
│  ├─ NanoPlot-report.html
│  └─ NanoStats.txt
├─ haplotype.blast.csv
├─ haplotypes.final.fasta
└─ hiv-64148_report.html # Will not be produced in non-HIV mode
```

> [!NOTE]
> Requires a non-existed directory otherwise the pipeline will interpreted that the output already existed and `--overwrite` option is needed to run.

### Required for some assemblers

#### `-r` / `--reference`

Reference genome in FASTA format to be used in reference-based assemblers \(iGDA, HaploDMF, RVHaplo\)

#### `-g` / `--genome-size`

Expected genome size required for running Canu and Flye when running in `--non-hiv` mode.

\(Example: `--genome-size 9.8k`\)

## Requires attention

These parameters are required for functaionality of the pipeline but have their own default values

### `-tech` (default: nanopore)

Technology used to generate the reads.

| Choice | Note |
| ------ | ---- |
| `nanopore` | Reads produced by Oxford Nanopore sequencer |
| `pacbio` | Reads produced by PacBio sequencer |

### `-qual` / `--quality` (default: raw)

Expected error rate

| Choice | Note |
| ------ | ---- |
|  `raw`   | <20% error |
| `corrected` | <3% error |
| `hifi` | <1% error (PacBio only) |
| `hq` | <5% error (ONT only, Guppy5+ SUP or Q20) |

### `-a` / `--assembler` (default: strainline)

Assembler selection.

| Choice | Note |
| ------ | ---- |
| `canu` | Use Canu for assembly |
| `flye` | Use Flye for assembly |
| `strainline` | Use Strainline for assembly |
| `goldrush` | Use GoldRush for assembly |
| `igda` | Use iGDA for assembly |
| `haplodmf` | Use HaploDMF for assembly |
| `rvhaplo` | Use RVHaplo for assembly |

## Optional

These parameters does not required for functaionality of the pipeline and has no default values for advance customization of the pipeline.

### `-ag` / `--assembler-args`

Path to a yaml file containing assembler's settings.

Examples of the configuration files can be found in `HIV-64148/example/example_settings` directory or [here](https://github.com/STTLab/HIV-64148/tree/production/example/example_settings).

to use the setting you can configure values within the yaml file and set up the pipeline with this argument as.

```bash
docker run ... hiv64148 run ... --assembler-args \<path-to-your-setting\>/your_setting.yaml
```

We've attempted to list all of the configurable parameters for each assembler, however, some parameters may be missed or deemed too complex, in some assembler such as Canu you can fine tuned each step of the assembly, in this case you should refer to the official documentation of each assembler for a full list of configurable parameter and put them in the configuration file following yaml format demonstrated in the example.

```yaml
# Example of a configuration for Strainline in yaml format.

# You can modify these values according to your needs and point
# -ag/--assembler-args argument to this file i.e. -ag <path-to-file>/strainline_params.yaml

# Minimum trimmed read length. (default: 1000)
minTrimmedLen: 1000
# Choose top k seed reads. (default: 50)
topk: 50
# Minimum read overlap length. (default: 1000)
minOvlpLen: 1000
```

Documentation for each assembler.

- [Canu](https://canu.readthedocs.io/en/latest/parameter-reference.html)
- [Flye](https://github.com/mikolmogorov/Flye/blob/flye/docs/USAGE.md#parameters)
- [Strainline](https://github.com/HaploKit/Strainline)
- [HaploDMF](https://github.com/dhcai21/HaploDMF)
- [RVHaplo](https://github.com/dhcai21/RVHaplo)

> [!IMPORTANT]
> In this release, custom parameter in yaml format does not supported for GoldRush and iGDA

### `-db` / `--blast_list`

Path to a FASTA file containing sequences you wish to use for BLAST OR `-db remote` if you want to use a remote NCBI BLAST server. (default: LosAlamos_db)

```text
# Example of FASTA file to be input for building a custom database
>K03455.1 Human immunodeficiency virus type 1 (HXB2), complete genome; HIV1/HTLV-III/LAV reference genome
TGGAAGGGCTAATTCACTCCCAACGAAGACAAGATATCCTTGATCTGTGGATCTACCACACACAAGGCTA
CTTCCCTGATTAGCAGAACTACACACCAGGGCCAGGGATCAGATATCCACTGACCTTTGGATGGTGCTAC
...
>AF380138.1 Monkeypox virus strain Zaire-96-I-16, complete genome
GTTAGTAAATTATATACATAATTTTATAATTAATTTAATTTTACTATTTTATTTAGTGTCTAGAAAAAAA
TGTGTGACCCACGACCGTAGGAAACTCTAGAGGGTAAGAAAAATCAATCGTTTATAGAGACCATCAGAAA
GAGGTTTAATATTTTTGTGAGACCCATCGAAGAGAGAAAGGATAAAAACTTTTTACGACTCCATCAGAAA
...
```

### `--non-hiv`

Toggle non-HIV mode. The process are the same in this mode, however, the pipeline will not make requests to Stanford HIV drug resistance database.

### ``
