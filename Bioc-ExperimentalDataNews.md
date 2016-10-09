## Overview

The ExperimentalDataNews blog brings out the huge value of [ExperimentData](http://bioconductor.org/packages/release/BiocViews.html#___ExperimentData) packages in the Bioconductor ecosystem.  These packages illustrate effectiveness of Bioc data structures in making outputs of influential experiments readily available for reanalysis or extended analysis, and for integration with other experiments.  This page will give a table of contents, annotated with brief commentary on data structure strategies employed in key contributions. 

## Genetic regulation of genomic variation

1. [dsQTL](https://github.com/vjcitn/MultiAssayExperiment/wiki/dsQTL) -- illustrates use of RangedSummarizedExperiment for DnaseI hypersensitivity (DHS) scoring on 1.4 million 100bp tiles, and describes how to use 1000 genomes genotypes to identify genetic loci associated with DHS.

2. [geuvPack](https://github.com/vjcitn/MultiAssayExperiment/wiki/geuvPack) -- a RangedSummarizedExperiment for the FPKM of the first eQTL analysis of the GEUVADIS data (transcriptomics of Coriell cells from various HapMap populations).

3. [yriMulti](https://github.com/vjcitn/MultiAssayExperiment/wiki/yriMulti) -- includes 450k methylation assays for YRI cohort members, and code for combining RNA-seq, 450k, and SNP genotyping data on this cohort into a MultiAssayExperiment instance.

## Integrative genomics of human cancer
