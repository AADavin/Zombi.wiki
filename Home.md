## Introduction

Zombi is a flexible platform of genome evolution written in Python 3.6 that can be used to generate species trees, genomes, gene trees or sequences.

## The three main modes

There are **three main modes** to run **Zombi**: **T** (species Tree), **G** (Genomes) and  **S** (Sequences) 

You must run the computations in sequential order. This means that:
Computing **genomes** requires having computed previously a species tree computed with the T mode, 
Computing **sequences** requires having computed previously **genomes** with the G mode.

Each main mode has different advanced options explained in each of the following sections:

* [Generating Species Trees (T)](https://github.com/AADavin/ZOMBI/wiki/Generating-Species-Trees)

* [Generating Genomes (G)](https://github.com/AADavin/ZOMBI/wiki/Generating-Genomes)

* [Generating a Sequences (S)](https://github.com/AADavin/ZOMBI/wiki/Generating-Sequences)

***

## Parameters

The parameters are read from a .tsv file that it can be modified with any text editor. 

Some of the parameters accept variable values. Those parameters can be easily seen in the parameters file because they have values composed of a letter and some numbers. For instance:

SPECIATION f:4 

EXTINCTION n:2,0.5

The letter before the colon indicates the type of distribution (f fixed, u uniform, n normal, l lognormal)

If you launch **Zombi** in the T mode with those parameters, the speciation rate will be 4, and the extinction rate will be sampled once at the beginning from a normal distribution of mean 2 and standard deviation 0.5. Watch out! If the sampled value is negative, the returned value will be the absolute value

***

## Sampling species

It is possible that we need to obtain a sample of all the surviving species in our datasets. In that case, we can resort to the script SpeciesSampler to prune the existing species and gene trees. The usage is

`python SpeciesSampler Mode ExperimentFolder`

This will generate new datasets in which the species that have been not sampled are removed from the output. The modes are:

* **i**: The user gives a file with the species that must be preserved (one species per line).
* **r**: The user gives a number between 0 and 1 to determine the fraction of species that are randomly sampled
* **n**: The user gives the total number of lineages that will be randomly sampled
* **w**: The user gives a file (.tsv) with the name of each lineage in the species tree and the probabilities of sampling that lineage. If the numbers add up to a number over 1, the values are normalized.

Samples are created in ./ExperimentFolder/SAMPLES

