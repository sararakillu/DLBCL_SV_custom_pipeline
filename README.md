# dlbcl-targeted-ngs-pipeline

## Description
This repository contains the bioinformatic pipeline used for the detection of genomic alterations in diffuse large B-cell lymphoma (DLBCL) using targeted next-generation sequencing (NGS) panel data.

The repository provides the workflow structure and analysis steps used during the study.

---

## Pipeline implementation

The pipeline is implemented using the **pypeman workflow framework**.  
The JSON file included in this repository describes the workflow structure, module dependencies, and execution logic used during the analysis.

---

## Input data

The pipeline expects **paired-end FASTQ files** generated from targeted NGS panel sequencing experiments.

Input data correspond to tumor DNA samples sequenced using an Illumina platform.

---

## Pipeline overview

The main analysis steps include:

1. Adapter trimming and preprocessing of raw sequencing reads.
2. Alignment of sequencing reads to the human reference genome using **BWA**.
3. BAM file processing, sorting, and indexing using **samtools**.
4. Generation of quality control and coverage statistics.
5. Somatic single nucleotide variant (SNV) and small indel detection using **GATK**.
6. Copy number variation (CNV) analysis from targeted sequencing data.
7. Structural variant (SV) detection using **Manta**.
8. Variant annotation using genomic databases and internal annotation resources.
9. Integration of variant calls and annotation results.
10. Manual inspection of candidate SVs using **Integrative Genomics Viewer (IGV)**.

---

## Structural variant detection

SVs were identified using the **Manta structural variant caller**, which detects genomic rearrangements based on paired-end and split-read signals.

Candidate SVs affecting lymphoma-related genes were prioritized based on:

- read support
- breakpoint consistency
- genomic context
- overlap with genes included in the targeted sequencing panel

Selected variants were manually reviewed using **Integrative Genomics Viewer (IGV)** to confirm breakpoint evidence.

---

## Software versions

- bwa v0.7.17-r1188  
- samtools v1.2  
- manta v1.5.0  
- GATK (somatic variant calling)

---

## Databases and annotations

Variant annotation integrates information from several genomic databases including:

- Ensembl
- HGMD
- dbNLvar

Additional internal annotation resources were used for variant interpretation.

---

## Data availability

Sequencing data generated in this study are available in the NCBI Sequence Read Archive (SRA) under BioProject accession:

PRJNA1346674

BioProject title: *Genomic profiling of diffuse large B-cell lymphoma using targeted NGS*

---

## Repository contents

DNA-reseq_somatic.json  
Workflow structure describing the pipeline modules and execution logic.
