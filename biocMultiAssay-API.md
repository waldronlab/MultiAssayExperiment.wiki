# Executive summary

The `MultiAssayExperiment` class can be used to manage results of diverse assays on a collection of samples.
Currently the class can handle assays that are organized as instances of `RangedSummarizedExperiment`, `ExpressionSet`, `matrix`, `GRangesList`, and `RangedVcfStack`.  Create new `MultiAssayExperiment` instances with the eponymous constructor, with arguments `elist` and `masterPheno`.

New classes can be added as long as their instances respond to 
- `samples()`, by returning a character vector of sample identifiers
- `features()`, by returning a character vector of feature identifiers
- `[i, j]`, by returning the restriction of the instance to features i and samples j
- `subsetSample(x, j)`, by returning the restriction of the instance to samples j
- `assay()`, by returning the numerical assay results in the form of a matrix

# Overview

The most important class exported by this package is the `MultiAssayExperiment` for coordinated representation of multiple experiments on partially overlapping samples, with associated metadata at the level of entire study and the level of "biological unit".  The biological unit may be a patient, plant, yeast strain, etc.  This package is designed around the following hierarchy of information:

**study** (highest level).  The study can encompass several different types of experiments performed on one set of biological units, for example cancer patients.  A `MultiAssayExperiment` represents a whole study, containing:
1. metadata about the study as a whole
2. metadata about each biological unit: for example, age, grade, stage for cancer patients
3. results from a set of experiments performed on the biological units
4. a map for matching data from the experiments back to the corresponding biological units.

**experiment**. A set of assays of a single type performed on some or all of the biological units.  It is permissible that an experiment may be performed only on a subset of the biological units, and may be performed in duplicate on some of the biological units.  For example, an *experiment* could be somatic mutation calls for some or all of the biological units.  

Experiments may be *ID-based*, where measurements are indexed identifiers of genes, microRNA, proteins, microbes, etc.  Alternatively, experiments may be *range-based*, where measurements correspond to genomic ranges that can be represented as `GRanges` objects, such as gene expression or copy number.  Note that for ID-based experiments, there is no requirement that the same IDs be present for different experiments.  For range-based experiments, there is also no requirement that the same ranges be present for different experiments; furthermore, it is possible for different samples within an experiment to be represented by different ranges.

**samples** (lowest level). An individual set of measurements performed on a single biological unit.  These measurements are indexed either by identifiers (IDs) or ranges, and these IDs or ranges are referred to here as *features*.

# `MultiAssayExperiment` class
## Overview

The `MultiAssayExperiment` class is the main representation of multiple experiment data. It contains all information required to subset and match sample identifiers with clinical records. 

## Structure
* __elist__ - slot of class `elist` containing data for each experiment/assay
    * contains "SimpleList" class from __S4Vectors__
* __masterPheno__ - slot of class `data.frame` describing the clinical data available across all experiments
* __sampleMap__ - slot of class `data.frame` of translatable identifiers of samples and participants
* __metadata__ - slot of any class providing additional information about the `MultiAssayExperiment` object
* __drop__ - slot of class `list` to keep a log of all residuals from subset operations

## Validity
* __elist__
	* `elist` `length` should be the same as the unique length of the `sampleMap` "assayname" column
	* element names of the `elist` should match the unique names in the `sampleMap` "assayname" column
	* sample names contained in the `elist` should match the sample names in the `sampleMap` "assay" column
* __masterPheno__
	* Ensure that this slot is of class `data.frame` 
* __sampleMap__
	* validity checks include checks for consistency between the `sampleMap` and the `masterPheno` clinical data slot
		* all names in the `sampleMap` "master" column must be found in the `masterPheno` clinical data slot
		* `sampleMap` "assayname" must of equal length as the `elist` experiment data slot
		* sample identifiers within the `sampleMap` "assay" column must be unique within each element of the `elist`
	
*Note*. These validity checks only apply when at least an `elist` slot is provided at `MultiAssayExperiment` object creation.

# `elist` class
## Overview

The `elist` slot and class is the driver for the `MultiAssayExperiment` class as it contains necessary data from experiments and sample identifiers. 
The purpose of the `elist` is to store results from a set of experiments, as a `SimpleList`. The list has one element per experiment performed.  

## Structure

* __elist__ - inherits from `SimpleList` with no additions. Contains separate validity checks and a show method. 

## Validity

* __elist__
	* Ensure that method functions such as `[` (bracket), `samples`, and `features` are possible.

Data classes tested to work as elements of `elist` are:

1. `matrix`
2. `ExpressionSet`
3. `RangedSummarizedExperiment`
4. `RaggedRangedAssay`
5. `RangedVcfStack`

Any data class that provides methods for `features()`, `samples()`, and `[` that return vectors can be used as an element of `elist`.

# Experimental approach to model and plot specifications

Given a `MultiAssayExperiment` instance with elements named 'a', 'b', we propose that formulae
can refer to the element names to select assays.  The `allLM_pw` function operates on four basic
inputs: a formula, a MultiAssayExperiment instance, and two optional transformation functions.
`mylms = allLM_pw(a~b, mae)` will compute all pairwise regressions of features in element `a` of `mae`
on features in element `b` of `mae`.  The result is a list with two components: the list of all `lm()`
fits, and a list of t-statistics for slopes.

`pwplot(a~b, f1~f2, mae)` will obtain feature `f1` from element `a` of `mae` and `f2` from element `b` of `mae`
and form the scatterplot of feature values across all samples common to the two assays.