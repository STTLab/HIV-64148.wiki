## Basic
After the setup is finished, you can attach a local directory to the container and run the pipeline with command `docker run`, with argument `-i` or `--input` as raw reads input in FASTA or FASTQ format; `-o` or `--output_dir` as a path to output directory. 

All of the file path set in the command section of the docker run must specified as a path within the container, not the system’s path.

Each time you run `docker run` Docker will create a new container from the specified image, be aware that each image cost certain amount of storage, thus, using `--rm` option is advisable as doing so will allow Docker to automatically clean up the container once the job is completed.
Another option we recommend setting Volume `-v` which will create an interface for handling files allowing you to connect your system data directory to the container for easy access. This is because the container is designed to be “isolated”, meaning that it is separated from your system, the only way to transfer files into or out of the container without using volume is through `docker cp` command [see more](), also if the container is deleted the data also get deleted.

The notation for using -v option is `-v <system_path>:<container_path>` for example if you want to connect `/home/user/my_project` from your system to /workspace in the container, you’d use `-v /home/user/my_project: /workspace` to establish the connection, allowing both you and Docker to access the file within the specified directory.

> [!NOTE]
> Path system for Windows is slightly different from MacOS and Linux path
> For example, on a Windows system, if you have your data on C:\ drive and the full path is C:\Work\HIV-64148\example you would use //c/Work/HIV-64148/example as a path to connect to Docker Volume. 


```shell
docker run \
    -v ${YOUR_WORK_DIR}:/workspace \
    --rm hiv64148:latest \
    hiv64148 run \
        -i /workspace/${YOUR_FASTQ} \
        -o /workspace/${YOUR_OUTPUT}
```

### Running the example

An example FASTQ file is provided in the example folder. Please replace `${EXAMPLE_DIR}` with the location of `HIV-64148/example` directory.

```shell
docker run \
    -v ${EXAMPLE_DIR}:/workspace \
    --rm hiv64148:latest \
    hiv64148 run \
        -i /workspace/Simulated_x2_Major_subtype_example_1.fastq \
        -o /workspace/example_output \
        -a strainline -ag="--minTrimmedLen 500 --minOvlpLen 1000 -t 1"
```

> [!NOTE]
> In this version, additional parameters only supported for Strainline. This is a known issue and it is under development for other assemblers.

### Switching between assemblers
To swith between differnet assemblers, user have to specify an `-a` or `--assember` argument with the desired assembler of choice `{canu,strainline,goldrush,metaflye,rvhaplo,haplodmf,igda} [default: strainline]`.

```shell
docker run \
    -v ./example:/workspace \
    hiv64148:latest \
    hiv64148 run \
        -i /workspace/${YOUR_FASTQ} \
        -o /workspace/${YOUR_OUTPUT} \
        --assember canu
```

> The created environment for non built-in assembler is not persistance, if you need to reuse the assembler installed in the container pleae use [`docke exec`](https://docs.docker.com/reference/cli/docker/container/exec/) to execute command on the container.

### Customize assembler parameters

Customized parameters for each assembler can be pass through with `-ag=` or `--assember-args=` argument, for the supported assembler argument, please refer to the documentation of your selected assembler.

```shell
docker run \
    -v ${YOUR_WORK_DIR}:/workspace \
    hiv64148:latest \
    hiv64148 run \
        -i /workspace/${YOUR_FASTQ} \
        -o /workspace/${YOUR_OUTPUT} \
        --assember strainline \
        --assember-args="--minTrimmedLen 500 --minOvlpLen 1000 -t 1"
```

### Offline functionality

This pipeline can be used offline with a limitation in accessing online database i.e. [Stanford HIV database](https://hivdb.stanford.edu/) the assembly and subtype identification with BLASTN will function normally and report will be generated as usual, however mutation and drug resistant profiles will be left blank. Noted that building the Docker image or installing additional assembler requires the Internet connection. The recomended workaround is to build the image on an online machine then install the desired assembler to the container and package it with `docker save` or creating a Singularity image.

### Assembly other viral genomes

This pipeline can be use to assemble genome of other viral genomes as well, for de novo assemblers, Canu, MetaFlye and GoldRush, the expected genome size must be changed to the size of your desired organism \(default: 9.8k for HIV-1 genome\), you can alter this value within the source code in `scripts/workflow/alternative_tools.py`. After the change, the Docker image must be rebuild with the same command specified above.

> Noted that the down-stream analyses are designed for use with HIV-1 genome only, for assembly of other viruses, `--no-report` argument should be specified to output only the assembly FASTA file.

For reference based assember the reference can be changed with `-r` or `--reference` parameter, no rebuild required.

## The pipeline

An implementation of HIV-64148 pipeline for HIV-1 genomic surveillance. The pipeline comprises three main stages: a read quality control analysis of long-read FASTQ files, followed by assembly using either de novo or reference-based assemblers, and concluding with the identification of HIV-1 subtype and drug resistance analysis.

To identify a subtype of each haplotype, the sequences are compared against a collection of selected 32 HIV strains consists of basic clades, CRFs and laboratory clones using BLAST, subtype of each haplotype is determined by a subtype of a sequence in the collection which returns a highest bitscore when aligned to the haplotype sequence.

Finally, to perform sequence analysis the haplotype sequences are submitted to [Sierra Web Service 2](https://hivdb.stanford.edu/page/webservice/), a GraphQL-based web service for accessing [Stanford HIV database](https://hivdb.stanford.edu/) which returns mutation and drug resistant profiles.

#### BLAST database

A selection of 12,000 HIV-1 genomes from the Los Alamos HIV-1 sequence database was included within the container to be used as a custom database for a local NCBI BLASTN used for HIV-1 subtype identification of the assembled quasispecies.

#### Output

Your output will be present in the directory specified with `-o` argument. The output will be structured in directories as follow.

```ascii
${output_directory}/
├─ NanoPlot_QC/
│  ├─ NanoPlot-report.html
│  └─ NanoStats.txt
├─ haplotype.blast.csv
├─ haplotypes.final.fasta
└─ hiv-64148_report.html
```