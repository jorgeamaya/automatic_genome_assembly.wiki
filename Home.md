# Pipeline for the distributed assembly of small genomic sequences

1. <a href="#what">What Is This Pipeline?</a>
1. <a href="#purpose">What Is This Pipeline For?</a>
1. <a href="#principles">What Design Principles Underlie This Pipeline?</a>

<a name="what" />

## What Is This Pipeline?

Knowing the origin of samples is fundamental to any study in population genetics, genomics, and ecology, but old barcoding methodologies are inadequate to work with today's large datasets. This pipeline solves the problem of having to produce genomic sequences from many samples of unknown origin. It combines a set of tools to assemble short genomic sequences, perform quality checks, and retrieve a ready-to-analyze alignment.

<a name="purpose" />

## What Is This Pipeline For?

This pipeline was created to provide an easy-to-use tool for field biologists, taxonomists, and epidemiologists who, having NGS data at hand, are in need of performing fast and reliable species identification and/or population genetics analysis.

<a name="principles" />

## What Design Principle Underlies This Pipeline?

This pipeline uses SLURM to distribute its many subprocesses in a HPCC. By dispersing its sub steps, this pipeline can lever the computational load, avoid dangerous overlaps, and optimize the delivery time of the final alignment. Also, the pipeline is foolproof: it will refuse to run and returns instructions when parameters are misplaced. Finally, this pipeline has been designed to work in a transparent fashion - all intermediate files can be retrieved so you, with your own scripts, can verify the underlying logic behind every step and if the results meet your expectations.

Instructions on how to adapt the pipeline to work with other schedulers are provided [[here|Migrating the pipeline to a non-SLURM system]].

This pipeline uses [MITObim](https://github.com/chrishah/MITObim) and [MIRA](http://mira-assembler.sourceforge.net/docs/DefinitiveGuideToMIRA.html) capabilities. Check their literature to understand how the assemblies are performed...