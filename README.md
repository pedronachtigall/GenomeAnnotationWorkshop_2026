<div align="center">
<center>

![GA_workshop_logo](/figs/GA_workshop_logo.png)

# Annotating genomes: the first step to gather biological meaning from genomic data

</center>
</div>

Welcome to the **Annotating genomes: the first step to gather biological meaning from genomic data** course! In this hands-on workshop, you will learn how to take a raw *de novo* genome assembly and transform it into a biologically meaningful resource by identifying repetitive elements, predicting protein-coding genes, assigning functional annotations, and assessing annotation quality.

This workshop was part of the [5th Oslo Bioinformatics Workshop Week](https://www.mn.uio.no/bils/english/events/oslo-bioinfomatics-week/oslo-bioinformatics-workshop-week-2026/), which took place from December 7 to December 11, 2026 at *Livsvitenskapsbygningen* (LVB; *The Life Science Building*), University of Oslo. The workshops were open to the scientific community in Oslo and the surrounding area.

## :suspect: Instructors

**Pedro G. Nachtigall**

**Thomas L. Koch**

## 🎯 Learning Objectives

By the end of this course, you will be able to:
1. **Identify and mask repetitive elements** in a genome assembly to prevent false-positive gene predictions.
2. **Perform *ab initio* and evidence-based structural gene prediction** using RNA-seq and protein homology data.
3. **Assign functional annotations** to predicted proteins.
4. **Evaluate and visualize** the completeness and quality of your final gene set.
5. **Manually inspect complex genomic regions** to ensure a comprehensive and accurate annotation of genomic regions that are error-prone.


## 🛠️ Prerequisites & Software Environment

| Category | Tools used |
| :--- | :--- |
| **Repeat masking** | RepeatModeler, RepeatMasker |
| **RNA-seq alignment & analysis** | HISAT2, SAMtools, fastp, StringTie, CodAn |
| **Structural annotation** | GALBA, Tiberius, ToxCodAn-Genome |
| **Functional annotation** | eggNOG-mapper, InterProScan |
| **Quality control & stats** | BUSCO, AGAT |
| **Visualization** | IGV, JBrowse, Geneious (paid) |
| **Misc** | BEDtools, GFFread, miniprot, BLAST |

Note: most tools are open-source and freely available.

<details>
<summary>Expand "Installing tools" </summary>

Installing a software is usually the most boring and time consuming step of any bioinformatics analysis. But we need to do it.

We can install each tool separately in the core system, but it can be too much work and time consuming (mainly due to specific dependencies and versions that each tool needs). To help with this issue, there are some softwares developed to make our life easier by creating and editing environments in your computer without altering your core system. The two main softwares (that are also open source) used for this purpose in bioinformatics are:

- [Apptainer](https://apptainer.org/) (former Singularity) is a system to activate environments with necessary dependencies to easily run computational tools and applications without the need to install them.

- [Conda](https://docs.conda.io/projects/conda/en/latest/index.html) is a software that allows to activate environments with an isolated workspace on your computer that contains a specific version of Python (or another language) and a distinct collection of software packages. 

Conda is designed for UNIX OS, such as Linux and MacOS, while Apptainer/Singularity is designed for Linux distributions only.

We will use Conda in this Workshop because it fits to both Linux and MacOS. However, feel free to give Apptainer/Singularity a try. There is several containers developed by bioinformaticians worldwide, which comprise most tools.

**Conda Installation**
To install Conda, we can follow its [guideline](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) for the Miniconda package, or just do as follow:
```
###################
# For Linux users #
###################
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh


###################
# For MacOS users #
###################
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
bash Miniconda3-latest-MacOSX-x86_64.sh -b -p $HOME/miniconda
```
- It will take a while.

After Conda installation, it may be good to add all conda channels properly in the following order:
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

Most bioinformatic tools are included in the `bioconda` channel, so we will set it most of the times to create environments as follow:
```
conda create -n new_env -c bioconda tool
```
- After creating the environment, you just need to activate it for running the tool: `conda activate new_env`
- Environments can be easily activated (`conda activate env`) and deactivated (`conda deactivate`).
- You don't need to deactivate an active environment to change for another environment.

For instance, we want to create an environment with `hisat2` and `samtools` for mapping RNA-seq reads. We can simply do the command below:
```
# create the env
    # -y accept the resolved environment to be created
conda create -y -n mapping_env -c bioconda hisat2 samtools seqkit gffread

# activate the environment
conda activate mapping_env

# run the commands for mapping reads, etc

# deactivate environment, if needed
conda deactivate
```
- You can look for all tools and packages available at bioconda channel here: [https://anaconda.org/channels/bioconda](https://anaconda.org/channels/bioconda).
- *Tip*: if you want to make your life a bit easier, you can take advantage of [Mamba](https://mamba.readthedocs.io/en/latest/index.html), which is a package that solve the best environment for all tools being installed in that specific environment (i.e., set the best versions for each dependencies needed by each tool). Just install it in your conda base (`conda install mamba`) and create environments using it: `mamba create -n my_env -c bioconda tool`.


**IGV**

Download and install IGV to visualize annotations and read coverage by following the instructions in this link: [https://igv.org/doc/desktop/#DownloadPage/](https://igv.org/doc/desktop/#DownloadPage/)

</details>
<br>

## 🐍 Case study - Venom gene annotation of *Bothrops insularis*
We will use the Golden lancehead (*Bothrops insularis*) as a model for this tutorial ([Nachtigall et al., 2026](https://doi.org/10.1093/gbe/evaf243)). This species is a venomous snake and has venom genes that comprise complex genomic regions, which suits well as a case study to manually inspect gene annotation.

This genome is publicly available in the NCBI ([PRJNA679826](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA679826/)) and [figshare](https://figshare.com/projects/Bothrops_insularis_genome/237995) repositories.

This genome has 18 chromosomes, but we will use two chromosomes containing two toxin families that are classified as major venom components and hard to annotate. Specifically, we will use chromosomes mi-1 and mi-4 that contains the toxin families snake venom metalloproteinase (SVMP) and phospholipase A2 (PLA2), respectively. 

SVMPs and PLA2s are gene families detected in tandem arrays (ranging from 2 to 36 copies side-by-side) in the genome of vipers and represent regions hard to annotate due to high similarity of paralog copies and close physical distance between genes. These duplications usually are accompanied by repetitive regions, which adds another layer of complexity on the genome annotation process.

To make it easier for the workshop, most files were previously subset and are in the subdirectory named "data". See the structure below:
```text
GenomeAnnotationWorkshop_2026/
├── data/
    ├── assembly/               # Input genome assembly (.fasta)
    |   └── genome.fasta.gz
    ├── annotation_reference/   # Folder containing annotation files to be used as reference (compare with the results obtained by the workshop)
    |   ├── gene_annotation.gtf.gz
    |   └── repeat_annotation.gff.gz
    ├── rnaseq/                 # Paired-end RNA-seq reads (.fastq.gz)
    |   ├── VG_R1.fastq.gz
    |   ├── VG_R2.fastq.gz
    |   ├── Kidney_R1.fastq.gz
    |   └── Kidney_R2.fastq.gz
    └── proteins/               # Reference protein database (.fasta)
        ├── venom_protein.fasta
        └── protein.fasta
```
 - The data is based on real sources and it was subset for teaching reasons. Remember that it is not completed.
 - All results obtained by following this workshop are available at the Zenodo repository DOI:[10.5281/zenodo.24979353](https://doi.org/10.5281/zenodo.24979353).

## Getting started

First, clone this repository to your computer, move to the data folder, and create a folder named "results".
```
git clone https://github.com/pedronachtigall/GenomeAnnotationWorkshop_2026
cd GenomeAnnotationWorkshop_2026/data/
mkdir results && cd results/

# decompress the genome files to be used in the analysis
gzip -d -k ../assembly/*.fasta.gz
```

Before starting, it is important to know about the file formats commonly used in the gene annotation process, such as FASTA/Q, GFF/GTF, BED and SAM/BAM. If you are not familiar with these file formats, expand the summary below to learn more about them. If these formats don't give you nightmares, just move to the next step!

<details>
<summary>Expand "File formats" </summary>

**FASTA & FASTQ**

FASTA is a simple, plain-text format used to store sequences. It is mainly used for genome assemblies, genes, and protein databases. Each entry consists of two parts: (1) the header, which starts with a ">" symbol followed by a sequence ID and description; and (2) the sequence, which comprises of nucleotide (A, C, G, T/U) or amino acid single-letter codes. See the example below:
```
>seq1 Human beta-globin gene
ATGGTGCACCTGACTCCTGAGGAGAAGTCTGCCGTTACTGCCCTGTGGGGCAAGGTGAAC
```

FASTQ is the standard output format from next-generation sequencing (NGS) machines. Because raw sequencing can introduce errors, FASTQ pairs each base with a confidence score. Every read takes up four lines: (1) the header, which starts with "@" followed by the read identifier and run metadata; (2) the sequence, which consists of the raw nucleotide sequence read (A, C, G, T, or N for unknown); (3) the separator line, which starts with a "+" sign and may contain details or notes about the run or sample (it is commonly empty); and (4) the quality, which consists of a string of ASCII characters—equal in length to the sequence—encoding the Phred quality score (error probability) for each base. See the example below:
```
@C00127:168:HL32FBCX3:2:2206:19317:48654
CTAAATACTCCAGGATTCGAACCTGGGACTCCTGCATGTTAGGCAGTTGTCTTAACCTCTACACCACTGGGTGCCTATATTTTTATCTGCTTTTCCTGGCTATATACCGGTATCTCATTTTCCAATTTCCCAAAAAAAGGAAAACAAACAT
+
GGGAGGGGGGGIGGGIIIIGIIGIIIGIIIIIIIGIIIIIIIGIGIIIIIIIIGIGIIIIIIGGGGGIIIIIGGIIGIGIGGGGGGGIGIIIIIGIIIIIIGGGIGGGIIIGIIIIIIIGGGGGIGIIGGIGGGGGIIIIIIIGIGIGIIG
```


**GFF and GTF**

GFF (General Feature Format) and GTF (Gene Transfer Format) are standard, 9-column tab-delimited text files used to map the locations and structures of genomic features (such as genes, exons, and transcripts) onto a genome assembly (or any type of biological sequence). Both share identical first eight columns using 1-based coordinates, differing mainly in how they organize relationships in the ninth column. Find more details about all the features and attributes [here](https://www.ncbi.nlm.nih.gov/genbank/genomes_gff/).

The 9-column has the following template:

```<seqname> <source> <feature> <start> <end> <score> <strand> <frame> [attributes]```

In brief, the main differences between GTF and GFF are:
| Feature | GFF | GTF |
| :------ | :--: | :--: |
| Column 9 syntax | `key=value;` : pairs separated by semicolons. | `key "value";` : pairs with values in quotes. |
| Hierarchy linking | Explicit parent-child links using ID and Parent tags. | Implicit grouping by sharing identical gene_id and transcript_id tags. |

Example for an annotation of a gene with 3 exons comprising the CDSs:
```text
seq1            ..................................
gene1            ================================    ID=gene1
mRNA1            ================================    ID=mRNA1;Parent=gene1
five_prime_UTR   ==                                  Parent=mRNA1
CDS1               ==....=====...........==          Parent=mRNA1 (3 rows)
three_prime_UTR                            ======    Parent=mRNA1
```

In a GFF, it will translate to:
```text
seq1    ann    gene    2    33    ID=gene1
seq1    ann    mRNA    2    32    ID=mRNA1;Parent=gene1
seq1    ann    five_prime_UTR    2    3    Parent=mRNA1
seq1    ann    CDS    3    4    Parent=mRNA1
seq1    ann    CDS    9    13    Parent=mRNA1
seq1    ann    CDS    25    26    Parent=mRNA1
seq1    ann    three_prime_UTR    26    33    Parent=mRNA1
```

In a GTF, it will translate to:
```text
seq1    ann    gene    2    33    gene_id "gene1";
seq1    ann    mRNA    2    32    gene_id "gene1"; transcript_id "gene1.t1";
seq1    ann    five_prime_UTR    2    3    gene_id "gene1"; transcript_id "gene1.t1";
seq1    ann    CDS    3    4    gene_id "gene1"; transcript_id "gene1.t1";
seq1    ann    CDS    9    13    gene_id "gene1"; transcript_id "gene1.t1";
seq1    ann    CDS    25    26    gene_id "gene1"; transcript_id "gene1.t1";
seq1    ann    three_prime_UTR    26    33    gene_id "gene1"; transcript_id "gene1.t1";
```


**BED**

BED (Browser Extensible Data) is a lightweight, tab-delimited text format used to define genomic regions and may specify how they should be displayed in genome browsers. Unlike GFF/GTF, which describe complex gene hierarchies, BED focuses on simple coordinates. A BED file requires at least 3 columns (<sequence_id><start><end>) and supports up to 12 columns to include more information about the region. Please, refer to this [link](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) in UCSC for more details.

**SAM & BAM**

SAM (Sequence Alignment/Map) and BAM (Binary Alignment/Map) are the standard file formats used to store nucleotide sequencing reads aligned to a reference genome. It basically contains the aligned regions between the reads and the reference by also keeping the mapping quality and other details about the alignment that can be relevant for downstream analysis. SAM is a human-readable, tab-delimited plain-text file. Because sequencing files contain millions of reads, SAM files are massive and slow to process, making them mainly useful for quick inspection or piping data between tools. BAM is the compressed, binary (BGZF) equivalent of SAM. It is much smaller, faster for computers to read, and can be indexed (.bai) for instant random access to specific genomic regions. Please, refer to this [link](https://genome.ucsc.edu/goldenPath/help/bam.html) in UCSC for more details

</details>
<br>

### Repeat annotation
The repeat annotation identify repetitive DNA, such as transposons and simple repeats, that can inflate substantially the number of false positives in the gene annotation step because repetitive elements often mimic coding signals or attract misleading sequence alignments. To handle such issue, we can soft-mask the genome by indicating repetitive regions with lower case. It allow gene annotation tools to take into account repetitive sequences without losing real coding regions. Soft-masking a genome means to lower case letters that represent repetitive sequences (see the example below). Hard-masking a genome means to replace repetitive sequences with 'N' (see example below) - this is typically not recommended as it removes a lot of information. To soft-mask a genome, we first need to identify the repetitive regions through a step known as repeat annotation.

```
# genome
ATCGATCGAAAAAAAAAAAAAAATCGATCGATCG

# soft-masked genome
ATCGATCGaaaaaaaaaaaaaaaTCGATCGATCG

# hard-masked genome
ATCGATCGNNNNNNNNNNNNNNNTCGATCGATCG

```

The repeat annotation can be performed using [RepeatModeler2](https://github.com/Dfam-consortium/RepeatModeler), to generate a *de novo* species-specific library, and [RepeatMasker](https://github.com/Dfam-consortium/RepeatMasker), to perform the annotation. We can complement the species-specific TE library using a curated TE library of snakes previously published ([Castoe et al., 2013](https://doi.org/10.1073/pnas.1314475110)).

This step can take a while. To make our life easier for the workshop, we have made the soft-masked genome available in the data subdirectory (i.e., ```genome.soft.masked.fasta```). But you can give it a try by expanding the section.

<details>
<summary>Expand "Repeat masking" </summary>

If you are on an Apple Silicon Mac (Platform: osx-arm64), you might have some issues installing this as RepeatModeler rely on some perl libraries that are not available on an ARM Mac. You should make another environment to install it usins Rosetta

```
# Install Rosetta
softwareupdate --install-rosetta --agree-to-license

# Install with conda
CONDA_SUBDIR=osx-64 conda create -n repeat_env -c conda-forge -c bioconda repeatmodeler
conda activate repeat_env
```

```
# run repeatmodeler
BuildDatabase -name Bothrops_insularis ../assembly/genome.fasta
RepeatModeler -database Bothrops_insularis -threads 8

# add a prefix
sed 's/>/>Binsularis_/g' Bothrops_insularis-families.fa > Bothrops_insularis-families.prefix.fa

# download the snakes TE set available and merge to the species-specific library
wget https://raw.githubusercontent.com/pedronachtigall/Repeat-annotation-pipeline/refs/heads/main/TElibs/BovB_CR1_TElib.fasta
wget https://raw.githubusercontent.com/pedronachtigall/Repeat-annotation-pipeline/refs/heads/main/TElibs/Boa_Snakes_Known_TElib_CLEAN.fasta
cat Bothrops_insularis-families.prefix.fa BovB_CR1_TElib.fasta Boa_Snakes_Known_TElib_CLEAN.fasta > Binsu_curated_TElib.fasta

#run repeatmasker
RepeatMasker -pa 20 -gff -s -a -inv -no_is -norna -xsmall -nolow -div 40 -lib Binsu_curated_TElib.fasta -cutoff 225 genome.fasta

```

- The `-pa` parameter in RepeatModeler and RepeatMasker refers to the number of threads to use. Set it accordingly to your machine.

</details>
<br>

A complete pipeline with commands and scripts used to perform the repeat annotation is well described in the following tutorial: [https://github.com/pedronachtigall/Repeat-annotation-pipeline](https://github.com/pedronachtigall/Repeat-annotation-pipeline)



### Gene annotation
Genome annotation is the identification of functional, structural and repetitive elements along a genome assembly. The methods and computational tools to perform gene annotation are continuously improving. The gene models identified by the current methods can represent true positives (correct location and structure), false positives (e.g., a protein sequence that has high coding potential, but it is just a random piece of DNA that looks with an ORF-like sequence), and false negatives (e.g., real protein genes not identified in the annotation process). Then, it is relevant to use two or more approaches to achieve a more comprehensive genome annotation.

#### Gene annotation: *ab initio*

Currently, the most used tools for *ab initio* gene prediction are [Tiberius](https://github.com/Gaius-Augustus/Tiberius) and [Helixer](https://github.com/usadellab/Helixer). Both are deep learning-based methods for *ab initio* eukaryotic gene structure prediction.

Both tools have available web-servers that allow us to easily perform gene prediction for small jobs (up to 500Mb genome size in Tiberius and up to 1Gb genome size in Helixer). Let's take advantage of this feature for the Workshop.

- Tiberius web-server: [https://bioinf.uni-greifswald.de/tiberius/](https://bioinf.uni-greifswald.de/tiberius/).
    - set it to use the `genome.soft.masked.fasta.gz` as input and the `Vertebrates` clade model

- Helixer webserver: [https://www.plabipd.de/helixer_main.html](https://www.plabipd.de/helixer_main.html)
    - set it to use the `genome.soft.masked.fasta` as input and the `Vertebrate` lineage-specific mode

<details>
<summary>Expand "Quick inspection of ab initio annotations" </summary>

How many genes were predicted by each tool?
```
grep -c -w "gene" tiberius.gtf
grep -c -w "gene" Bothrops_insularis_run1_helixer.gff3
```

How many transcripts?
```

```

</details>
<br>


#### Gene annotation: evidence-based
There are tools designed to perform gene annotation using evidences, such as proteins and transcriptomic data. Here, we will use [GALBA](https://github.com/Gaius-Augustus/GALBA), which is a pipeline for fully automated prediction of protein coding gene structures with AUGUSTUS in novel eukaryotic genomes for the scenario where high quality proteins from one or several closely related species are available.

##### Design a protein set from closely related species
Survey protein databases to retrieve protein sequences from closely related species to be used as protein evidence. Here, we will use protein sequences available from some snakes and lizard species available at NCBI and ENSEMBL databases. But you can survey more species and databases to have a nice set of protein sequences as evidence for your target lineage.

```
#snakes
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/039/797/435/GCA_039797435.1_Cadamanteus_3dDNAHiC_1.2/GCA_039797435.1_Cadamanteus_3dDNAHiC_1.2_protein.faa.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/009/769/535/GCF_009769535.1_rThaEle1.pri/GCF_009769535.1_rThaEle1.pri_protein.faa.gz
wget https://ftp.ensembl.org/pub/release-115/fasta/naja_naja/pep/Naja_naja.Nana_v5.pep.all.fa.gz

#lizards
wget https://ftp.ensembl.org/pub/release-115/fasta/anolis_carolinensis/pep/Anolis_carolinensis.AnoCar2.0v2.pep.all.fa.gz
wget https://ftp.ensembl.org/pub/release-115/fasta/pogona_vitticeps/pep/Pogona_vitticeps.pvi1.1.pep.all.fa.gz
wget https://ftp.ensembl.org/pub/release-115/fasta/varanus_komodoensis/pep/Varanus_komodoensis.ASM479886v1.pep.all.fa.gz

zcat *.fa.gz *.faa.gz > snake_lizard.protein.fasta
```

 - *Tip*: we can also use the protein sequences available at the BUSCO database for your target lineages, which consists in a set of orthologous conserved proteins detected at single loci in most genomes available for that specific lineage. For instance, our target species is a snake and BUSCO has a set of proteins available for squamates (which comprise lizards and snakes) and it can be used to complement the protein database used as evidence for the gene annotation. You can read more about the BUSCO tool and its databases [here](https://busco.ezlab.org/busco_userguide.html). 


##### Design of a species-specific protein set using RNA-seq data from one or more tissues
We will use RNA-seq evidence from two tissues for this tutorial, but using more tissues is recommended to improve the gene annotation. Specifically, we will use RNA-seq obtained from venom gland and kidney tissues. You can check all other RNA-seq data available for our model species [here](https://github.com/pedronachtigall/Binsularis_genome/tree/main#estimate-expression-level), if you want to give it a try with more datasets.

The raw data data we used to generate the files for the case study are listed below:
| Sample ID | Data type | NCBI accession | Files in "rnaseq" folder |
| :-------- | :-------: | :------------: | :------------: | 
| SB1851_VG_rna | RNA-seq | SRR32358140 | VG_R1.fastq.gz,VG_R2.fastq.gz |
| SB1851_Kidney_rna | RNA-seq | SRR32358148 | Kidney_R1.fastq.gz,Kidney_R2.fastq.gz |

<details>
<summary>Expand "Commands to download RNA-seq data and trim adapters" </summary>

We have made a subset of both datasets available here, but find the commands needed to download the raw data and trim adapters below. To download data from SRA/NCBI using fasterq-dump, you will need to install the [SRA Toolkit](https://github.com/ncbi/sra-tools).
```
# download data from SRA/NCBI
fasterq-dump --split-files SRR32358140
fasterq-dump --split-files SRR32358148

# trim reads
fastp --compression 4 -i SRR32358140_R1.fastq.gz -I SRR32358140_R2.fastq.gz -o VG_R1.trimmed.fastq.gz -O VG_R2.trimmed.fastq.gz
fastp --compression 4 -i SRR32358148_R1.fastq.gz -I SRR32358148_R2.fastq.gz -o Kidney_R1.trimmed.fastq.gz -O Kidney_R2.trimmed.fastq.gz
```

</details>
<br>

<details>
<summary>Expand "Install tools to map RNA-seq reads and retrieve transcripts" </summary>

```
conda create -n mapping_rnaseq hisat2 samtools stringtie gffread subread
conda activate mapping_rnaseq
```
</details>
<br>

The commands to index the genome, map RNA-seq reads, and retrieve transcripts:
```
# index the genome
hisat2-build -p 20 ../assembly/genome.fasta GINDEX

# map reads
for SAMPLE in VG Kidney; do
hisat2 --dta -p 20 --rg-id ${SAMPLE} --rg SM:${SAMPLE} --summary-file ${SAMPLE}_hisat2_summary.txt -x GINDEX -1 ../rnaseq/${SAMPLE}_R1.fastq.gz -2 ../rnaseq/${SAMPLE}_R2.fastq.gz -S ${SAMPLE}.sam
samtools view -@ 20 -b -S -o ${SAMPLE}.bam ${SAMPLE}.sam
rm ${SAMPLE}.sam
samtools view -@ 20 -b -F 4 ${SAMPLE}.bam > ${SAMPLE}_mapped.bam
rm ${SAMPLE}.bam
samtools sort -@ 20 ${SAMPLE}_mapped.bam -o ${SAMPLE}_mapped.sorted.bam
rm ${SAMPLE}_mapped.bam
samtools index ${SAMPLE}_mapped.sorted.bam
done

# merge bam files from more than one RNA-seq dataset
samtools merge merged.bam VG_mapped.sorted.bam Kidney_mapped.sorted.bam
samtools index merged.bam

# retrieve transcripts
stringtie -p 6 -o transcripts.gtf merged.bam
gffread -w transcripts.fasta -g ../assembly/genome.soft.masked.fasta transcripts.gtf
```

- The `-p` and `-@` parameters refer to the number of threads to use. Set it accordingly to your machine.

<details>
<summary>Expand "Extra tips to check the mapped reads and assembled transcripts" </summary>

To check the number and percentage of mapped reads, you can inspect the summary output by hisat2.

```
less VG_hisat2_summary.txt
less Kidney_hisat2_summary.txt
```
- What was the mapping rate? How many reads have aligned to the genome?

To check the number of transcripts, you can easily run grep with count parameter in the FASTA file output by StringTie.

```
grep -c ">" transcripts.fasta
```
- How many transcripts were assembled?

Remember, these transcripts were assembled based on the merge mapped reads of VG and Kidney samples. So, this set contain transcripts expressed in both tissues. Will it change if we assemble transcripts using data from one tissue only? Why not give it a try to check how it goes?

</details>
<br>

The RNA-seq data can also be used to retrieve counts for each annotated gene. Ok, we are still in the annotation process. But it may be useful later on. You can give it a try now, with the reference annotation, or later on.

<details>
<summary>Expand "Estimating expression level" </summary>

```
# retrieve raw counts
featureCounts -T 20 -t CDS -g gene_id -a ../annotation_reference/gene_annotation.gtf -o RNAseq_counts.txt VG_mapped.sorted.bam Kidney_mapped.sorted.bam

# explore this file to check the differences of counts for genes between both datasets
less RNAseq_counts.txt
```

</details>
<br>

We can predict CDSs from transcript o design a species-specific protein set to be used as evidence in GALBA. To do this, we will use [CodAn](https://github.com/pedronachtigall/CodAn) ([Nachtigall et al., 2020](https://doi.org/10.1093/bib/bbaa045)) with the vertebrate model designed to identify full-length CDSs. CodAn is a tool designed to predict CDSs with high accuracy of transcripts from Eukaryote species using pre-trained models.

<details>
<summary>Expand "Install CodAn" </summary>

```
conda create -n codan_env codan
conda activate codan_env
```
</details>
<br>

```
# download and unzip the vertebrate full model
wget https://github.com/pedronachtigall/CodAn/raw/refs/heads/master/models/VERT_full.zip
unzip VERT_full.zip

# predict CDSs
codan.py -t transcripts.fasta -o CodAn_output/ -m VERT_full/
```

<details>
<summary>Expand "How many proteins were predicted from the transcripts?" </summary>

```
grep -c ">" CodAn_output/PEP_sequences.fasta
```

</details>
<br>

**Important question to think about:** If we have retrieved transcripts from the target species using RNA-seq from the same species, why not using the annotation file from StringTie and the proteins predicted using CodAn as our final annotation file?

<details>
<summary>Expand to check the answer or think for yourself first </summary>

We can use it as our final annotation; however, there is some key limitations here.

 * **Expression can be tissue and temporal specific**: Genes that are not expressed in the sampled tissues, conditions, or developmental stages will be completely missed.
 * **Partial gene models**: Low-coverage transcripts often assemble into partial transcripts rather than full-length genes (i.e., we end up with broken genes).
 * **No functional or ORF distinction**: StringTie outputs transcript coordinates (GTF), not protein coding sequences (CDS) or gene functions; we still need to do additional steps to assign the coordinates of proteins predicted by CodAn to the genome. It needs to be followed by functional annotation to assign biological roles.

If you have sampled several tissues and developmental time coupled to high depth of RNA-seq for your target species, it may be an approach to set your final annotation file.

</details>
<br>

##### Generate the final protein set
Here, we will merge the proteins downloaded from squamates and the species-specific proteins predicted from the transcriptomic data. But you take advantage of any other source of proteins for your target lineage.

```
cat CodAn_output/PEP_sequences.fa snake_lizard.protein.fasta > FINALProteinDB.fasta
```

##### Run GALBA to perform gene annotation
The command to run GALBA with the final protein set as evidence:
```
galba.pl --threads 20 --genome=assembly/genome.soft.masked.fasta --prot_seq=FINALProteinDB.fasta
```

- The `--threads` parameter refers to the number of threads to use. Set it accordingly to your machine.
- It may take a while to finish (> 2 hours). To make our life easier for the workshop, we have made GALBA output available.


<details>
<summary>Expand "How many proteins and isoforms (transcripts from the same gene) were predicted by GALBA?" </summary>

```
# to count number of isoforms
grep -c ">" GALBA/galba.aa

# to count number of genes
grep -c -w "gene" GALBA/galba.gtf 
```

</details>
<br>

#### Gene annotation: annotation transfer
Annotation transfer or "liftover" is the computational process of mapping genomic coordinates and biological features (like genes, exons, or variants) from one reference genome assembly to an unannotated genome assembly. Briefly, annotations of an annotated genome are transferred to homologous intervals in the target genome. 

It is useful to transfer data from an older reference genome (e.g., human hg19) to a newer, more accurate version (e.g., human hg38) and/or to transfer well-studied annotations from a model organism onto a newly sequenced, closely related species (e.g., transfer annotations from the mouse ***Mus musculus*** to another mouse species).

There are many tools to perform annotation transfer, such as [TOGA](https://github.com/hillerlab/TOGA), [LiftOff](https://github.com/agshumate/Liftoff), and [LiftOn](https://github.com/Kuanhao-Chao/LiftOn). Each one has its own pros and cons and the decision on which tool to use or not, will be heavily dependent on your target species and the availability of well-annotated reference genomes for closely related species.

This approach can be limited by returning erroneous annotations and avoiding the identification of novel genes. For instance, complex genomic regions present features that represent issues for this approach. The proportion of repeat elements, duplications, deletions, and rearrangements are major issues not handled well by this approach, which results in a clean lift of annotations caused by low-quality genomic alignments in such regions.

We will skip transfer annotation for this Workshop, but we strongly recommend you to learn about this approach in details, once it could be useful for your target species (i.e., if your target species has a well-annotated genome from a closely related species, it may be worth to give it a try). 

#### Quality control
After we have performed the genome annotation we need to know how it went. One commonly used tool for this is BUSCO (Benchmarking Universal Single-Copy Orthologs). BUSCO tells us the recovery of expected single-copy orthologs from well curated database, which can be found for different taxonomic classes, such as metazoa, molluscs, or sauropsidia. Typically we want to have as high a busco-score as possible, but since we are working on a small subset of the genome, we will not achieve this.

```
busco -i GALBA/galba.aa -m proteins -l sauropsida_odb10 -o busco_annotation
```

Another useful strategy is to calculate basic gene statistics, such as the gene number, length, exons per gene, etc. One tool that can do this is AGAT.

```
agat_sp_statistics.pl --gff GALBA/galba.gtf -o stats.txt
```

There are also other methods to assess the quality of gene annotation. Such as:

* Calculate a global score of proteome accuracy, which can be obtained using [psauron](https://github.com/salzberg-lab/PSAURON). It is a machine-learning approach with a model trained on protein data from more than 1,000 species. Briefly, it provides provides a global accuracy score for a proteome, but also provides transcript scores, which can be useful for filtering potential false-positive gene models.

* If there is a well-annotated genome from a closely related species available, you can take advantage of comparing protein using alignment tools, such as BLASTX and DIAMOND, to compare the proteins of both species. It may reveal wether the predicted gene models represent complete or near-complete protein predictions and also if your set of gene is comprehensive.

* RNA-seq read alignment rate when using the extracted gene sequences for one or more tissues may reveal whether the gene set is comprehensive. High mapping rates will indicate a complete gene set. However, remember that gene expression is tissue- and time-specific.

* We can also compare the different annotation sets obtained by each approach to check which one has higher quality than the other. To do this, we can use [GffCompare](https://github.com/gpertea/gffcompare) to compare different GFF files derived from the same genome assembly. GffCompare inputs a “query” GFF to a “reference” GFF, and outputs a parseable text file (`.stats`) describing how well the base pairs, exons, introns, and transcripts match each other. This approach can be also useful when you have a set of manually curated genes and want to use these as a measure to check the overall gene annotation.
    * A simple command can do the job: `gffcompare -r annotation1.gff annotation2.gff -o output_prefix`

### Visualization
It can be highly valuable to visually inspect the different annotations we have obtained and the data that underlie it. This can be done with a genome browser such as IGV. It can be downloaded [here](https://igv.org/doc/desktop/#DownloadPage/).

When you have it installed, load the genome, protein annotations, and mapped RNA-seq data (bam files) and see how these compare.

### Functional annotation
Functional annotation is the process of assigning biological meaning (e.g., molecular functions, metabolic pathways, and cellular roles) to predicted genes or protein sequences. InterProScan and eggNOG-mapper are two of the most widely used bioinformatics tools for this task, using complementary strategies to predict the functional roles of a protein. eggNOG-mapper is orthology-based, it compares the query sequences against precomputed orthologous groups and phylogenies in the eggNOG database. By identifying true evolutionary orthologs (and filtering out paralogs that may have diverged in function), it transfers rich functional labels—including Gene Ontology (GO) terms, KEGG pathways, COG categories, and predicted gene names to the analyzed sequences. InterProScan is domain & signature-based, it scans protein sequences against predictive models (signatures, motifs, and conserved domains) aggregated from over a dozen member databases (i.e., Pfam, SUPERFAMILY, and PROSITE) within InterPro. Instead of relying on whole-protein evolutionary history, it infers function based on specific structural or functional building blocks present in the sequence.

There are no best practices about functional annotation, but researchers often run both tools together as part of their annotation pipelines to combine eggNOG-mapper’s broad pathway context with InterProScan’s precise domain-level evidence.

Both tools need large databases and they are not simple to set-up. Both has web-servers available that we can take use for the Workshop to avoid too much pain.

- EggNOG-mapper has a web-server to a painless run up to 100,000 sequences: [https://eggnog-mapper.cgmlab.org/](https://eggnog-mapper.cgmlab.org/)

- InterProScan alo has a web-server, but it is too slow and it allows up to 100 sequences at a time: [https://www.ebi.ac.uk/interpro/search/sequence/](https://www.ebi.ac.uk/interpro/search/sequence/)

For the purpose of this workshop, we will just run EggNOG-mapper. But we recommend you to give InterProScan a try later on as well.

### ToxCodAn-Genome
In our case study, we aim to have a comprehensive and accurate annotation of venom genes. Then, we can take advantage of [ToxCodAn-Genome](https://github.com/pedronachtigall/ToxCodAn-Genome), which is a tool designed specifically to handle the issues related to venom gene annotation ([Nachtigall et al., 2024](https://doi.org/10.1093/gigascience/giad116)). ToxCodAn-Genome has its own [guide](https://github.com/pedronachtigall/ToxCodAn-Genome/tree/main/Guide) to annotate toxin genes, which can be used as a resource for your future projects. For now, we will keep it a bit simple due to time constraints.

Our target species is a viper and we will use the Viperidae database avialable. For this tutorial, we will use only this database as a source for annotation of toxin genes, but ToxCodAn-Genome has a parameter to include a species- or target-specific database (created by the user) or transcriptomic data from the venom tissue (parameter ```-C```). For instance, we can assemble the transcripts using the venom gland RNA-seq and perform prediction of toxin CDSs using a tool designed specifically to analyze snake venom gland transcriptomics, [ToxCodAn](https://github.com/pedronachtigall/ToxCodAn) ([Nachtigall et al. 2021](https://doi.org/10.1093/bib/bbab095)). See the "[Custom toxin database](https://github.com/pedronachtigall/ToxCodAn-Genome/tree/main/Guide#custom-toxin-database)" section in ToxCodAn-Genome's guide for better details.

<details>
<summary>Expand "Installing ToxCodAn-Genome" Section</summary>

```
# install the conda environment
conda create -n ToxcodanGenome -c bioconda python biopython pandas blast exonerate miniprot gffread hisat2 samtools stringtie trinity spades
# git clone the ToxCodAn-Genome repository
git clone https://github.com/pedronachtigall/ToxCodAn-Genome.git

# add the bin to your PATH - use the proper one for linux or MacOS
#echo "export PATH=$PATH:$PWD/ToxCodAn-Genome/bin/" >> ~/.bashrc.   # if Linux
#echo "export PATH=$PATH:$PWD/ToxCodAn-Genome/bin/" >> ~/.zshrc.  # if MacOS

# apply "execution permission" to all bin executables in "ToxCodAn-Genome/bin/"
chmod +x ToxCodAn-Genome/bin/*

# activate the environment to run ToxCodAn-Genome
conda activate ToxcodanGenome
```

</details>
<br>

Commands to run ToxCodAn-Genome:
```
# download the Viperidae database
wget https://raw.githubusercontent.com/pedronachtigall/ToxCodAn-Genome/main/Databases/Viperidae_db.fasta

# run ToxCodAn-Genome
toxcodan-genome.py -c 6 -g ../assembly/genome.fasta -d Viperidae_db.fasta
```

- The `-c` parameter refers to the number of threads to use. Set it accordingly to your machine.

- *Note*: ToxCodAn-Genome was designed to annotate toxin genes, but it can be applied to annotate analogous cases of functional gene categories presenting similar genomic features to those observed in toxin families. For example, chemosensory genes, opsin genes, olfactory receptor genes, major histocompatibility complex genes, fetuin metalloproteinase inhibitor genes, hox genes, and any other gene family expanded during evolution and adaptation of lineages can be annotated by this tool. You may just need to create specific databases for you case study.

ToxCodAn-Genome output:
```text
ToxCodAnGenome_output/
├── annotation_removed.txt            # annotated venom proteins removed because seems wrong annotation, but can be inspected
├── annotation_warning.txt            # annotated venom proteins that need further inspection
├── matched_GTFs/                     #files used during processing of ToxCodAn-Genome that can be inspected, if needed
│   └── several files in GTF format
├── matched_regions.gtf               # annotation file with venom proteins from database matching to the genome
├── toxin_annotation.gtf              # the annotated venom proteins
├── toxin_annotation_cds.fasta        # the CDS of annotated venom proteins
└── toxin_annotation_pep.fasta        # the peptide sequences of annotated venom proteins
```

<details>
<summary>Expand "Inspecting ToxCodAn-Genome output" </summary>

How many venom proteins were identified using ToxCodAn-Genome?
```
grep -c ">" ToxCodAnGenome_output/toxin_annotation_pep.fasta
```

How many PLA2 and SVMPs?
```
grep -c "PLA2" ToxCodAnGenome_output/toxin_annotation_pep.fasta
grep -c "SVMP" ToxCodAnGenome_output/toxin_annotation_pep.fasta
```
 - Which venom family has more genes?

</details>
<br>

### Manual inspection of genomic complex regions
As mentioned before, gene annotation tools can accurately annotate most genes, mainly genes that are single loci (i.e., genes that contains only one copy in the genome). For genes that are highly duplicated and comprising a tandem array (i.e., two or more copies of the same gene located side by side), these tools often fail due to features comprising these genomic regions. In this sense, we need to manually inspect such genomic regions to ensure a comprehensive and error-free gene annotation.

We will inspect the venom genes of *Bothrops insularis* to learn how to review complex genomic regions. We will look specifically into the regions of SVMP (`Binsu_mi-1:5445735-6936725`) and PLA2 (`Binsu_mi-4:18015256-18026210`).

In addition to what has been used for annotation, we can also perform protein alignment of known venom proteins to help on the review process. We will use [miniprot](https://github.com/lh3/miniprot) for the protein alignment in the genome. The protein set we will use are derived from the golden lancehead genome, but it is just to be practical for the Workshop.
```
miniprot -t6 --gff ../assembly/genome.fasta ../proteins/venom_protein.fasta > venom_protein_miniprot.gff
```

Let's open the genome and the following tracks in **IGV**:
  * Reference assembly (`.fasta` + `.fai` index)
  * Gene predictions from GALBA, Tiberius, Helixer, and ToxCodAn-Genome (`.gff3` or `.gtf`)
  * Transcriptomic evidence: RNA-seq alignments (`.bam` + `.bai`) and/or assembled transcripts (`.gtf`/`.bed`)
  * Protein homology alignments (`.gff`)

Optionally, you can also add the repeat annotations (`.gff3`/`.bed` from RepeatMasker) to check for additional features.

#### Load and configure tracks
  * Open **IGV** and load your indexed reference genome (`Genomes > Load Genome from File`).
  * Load the annotations, RNA-seq, protein homology, and/or repeat tracks (`File > Load from File` or just drag it to the viewer).
  * Right-click on the RNA-seq `.bam` track and enable **Show Splice Junctions** (Sashimi plot) to easily visualize intron boundaries and read support.

#### Identify problematic loci
Let's scan the target regions and check for the features mentioned in class:
  * **Split models:** A single gene broken into two or more adjacent models.
  * **Merged (chimeric) models:** Two distinct neighboring genes falsely fused into one transcript.
  * **Missing exons/UTRs:** RNA-seq coverage extending beyond the predicted start or stop codons.
  * **Intron retention or false introns:** Splice junctions that contradict canonical splice sites (`GT-AG`) or RNA-seq read alignments.

#### Evaluate evidence layers
For each candidate locus, weigh the evidence in the following order of confidence:
  * **RNA-seq:** Check read depth, exon-intron boundaries, and strand orientation. Look for consistent splice junctions across multiple reads.
  * **Protein Homology:** Compare to known proteins from closely related species to confirm conserved exon structure, reading frame, and expected protein length.
  * **OPTIONAL: Repeat Masks:** Check if predicted exons overlap with transposable elements (TEs) or low-complexity repeats, which often cause false-positive gene calls.

#### Verify the CDSs (a.k.a., open reading frames [ORFs])
* Zoom in to the nucleotide/amino acid level in IGV to confirm:
  * A valid start codon (`ATG`).
  * An uninterrupted reading frame across all exon junctions.
  * A valid stop codon (`TAA`, `TAG`, or `TGA`).
* Flag models with internal stop codons or frameshifts as potential **pseudogenes** or **assembly errors** (verify underlying assembly quality using raw sequencing reads, if available).

#### Document and edit gene models, when needed
  * Record coordinates, gene IDs, and specific issues in a tracking spreadsheet (e.g., `gene_id`, `scaffold:start-end`, `issue_type`, `action_taken`, `evidence_used`).
  * Apply structural edits directly in the annotation file.
  * Run a validation tool (such as `gffread` or `AGAT`) to ensure formatting and phase integrity before downstream analysis:
   ```bash
   agat_sp_statistics.pl --gff curated_annotations.gff3 -o stats.txt
   ```

There is a guide available to annotate and manually inspect venom genes as part of ToxCodAn-Genome tool here: [https://github.com/pedronachtigall/ToxCodAn-Genome/tree/main/Guide](https://github.com/pedronachtigall/ToxCodAn-Genome/tree/main/Guide). It was developed to resolve venom gene annotation, but it may fit to any complex genomic region and it will certainly help you and your peers on any genome annotation task. We recommend you to use it in your future research.

### Filtering annotation

It can be a critical quality-control step because raw genome annotation pipelines, especially *ab initio* tools, can predict many false-positive gene models. These false-positive can be a result of fragmented assembly artifacts or regions with statistical coding potential that are not tru proteins. Filtering the annotation can help to remove spurious anntoations.

The most common red flag are gene models that are single-exon, unusually short, and show near-zero RNA-seq expression (but remember the details regarding tissue sampling). Such features reveal gene models that are candidates for removal, as genuine functional genes rarely share all three traits. Have in mind that there is no universal threshold, i.e., gene structure, intron length, and genome complexity vary wildly across organisms and gene families. Then, it needs to be carefully decided to your target species. You may need to iteractively fine-tune it to find an optimal threshold for your decision making. Effective filtering requires exploring your specific dataset (e.g., plotting length vs. expression distributions) to find a custom cutoff that removes false positives without sacrificing true biological discoveries. 

Another relevant filtering relies on performing repeat-based filtering. Despite we use soft-mask genome the gene annotation step may predict gene models from transposable elements (TEs) and repetitive protein sequences. Repetitive elements can actually be long and actively expressed, meaning they can easily slip basic intrinsic filters of annotation tools. One approach to filter such repeat-based gene models is to align the predicted protein sequences against a curated repeat database (such as the repeat protein library distributed with [funannotate](https://github.com/nextgenusfs/funannotate)) using a fast aligner like [DIAMOND](https://github.com/bbuchfink/diamond) blastp to identify genes that are actually transposases, reverse transcriptases, or viral remnants.

The filtering step of a genome annotation to remove false-positives will certainly help in your downstream analysis. It is also beneficial to avoid that erroneous annotations can be maintained for use in future genome annotation projects.

We are not covering this step in this Workshop, but we strongly recommend you to include it in your analysis.

## Closing remarks
Thanks you for reaching to the end of this Workshop! We hope you had learned novel skills that will help you move forward with your own projects.

We’ve gone from raw assembly files to deciphering the biological stories hidden inside the genomic sequences. Whether you were running your first command-line pipeline or refining complex structural and functional predictions, your dedication to work on the details (remind that "the devil is in the details") is what makes downstream genomics possible.

Remember that annotation is an iterative process, in which tools evolve, databases grow, and there is always more to uncover.

For further questions, discussions, feedback, and any help. Please, be in touch!

Happy analysis! 🍻
