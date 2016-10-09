The [dsQTL](http://bioconductor.org/packages/release/data/experiment/html/dsQTL.html) package is based on data released in conjunction with [Degner et al. (2012)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3501342/), _DNase I sensitivity QTLs are a major determinant of human expression variation_.

This package provides access to data from a very high-resolution assay of chromatin accessibility.

    > data(DHStop5_hg19)
    > DHStop5_hg19
    class: RangedSummarizedExperiment 
    dim: 1465442 70 
    metadata(2): MIAME annotation
    assays(1): scores
    rownames(1465442): dhs_chr1_10402 dhs_chr1_10502 ... dhs_chr22_51228236 
      dhs_chr22_51234736
    rowData names(0):
    colnames(70): NA18486 NA18498 ... NA19239 NA19257
    colData names(9): naid one ... male isFounder