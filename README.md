# DLBCL_SV_custom_pipeline

## Description
This repository contains the bioinformatic pipeline used to detect structural variants using targeted NGS panel data.

## Pipeline overview
The pipeline was designed to identify structural variants affecting lymphoma-related genes in targeted next-generation sequencing (NGS) panel data.

Main analysis steps include:

1. Alignment of sequencing reads to the human reference genome using BWA.
2. BAM file processing and indexing using samtools.
3. Structural variant calling using Manta.
4. Filtering of candidate structural variants based on read support and genomic context.
5. Manual review of selected variants using Integrative Genomics Viewer (IGV).

## Software versions

- bwa v0.7.17  
- samtools v1.17  
- manta v1.6.0  

## Notes
Due to ethical and privacy restrictions related to patient data, sequencing datasets are not publicly available. This repository provides the bioinformatic workflow used for structural variant detection.
