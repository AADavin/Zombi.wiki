# UNDER CONSTRUCTION

In this tutorial, we will use the **Gm** mode to generate genomes that have evolved according to empirical rates of evolution, in this case, Duplication, Transfer and Loss rates estimated in a dataset of Cyanobacteria.  The different event rates were computed using ALEml undated using the CPPs in [Davin et al 2018](https://www.nature.com/articles/s41559-018-0525-3) and can be found [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/CyanoRates.tsv). You can try as well with rates of evolution inferred in Archaea (from the same paper), using the rates [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/ArchaeaRates.tsv).

***

## Introduction

![](https://github.com/AADavin/ZOMBI/blob/master/Images/DCyano.png)
![](https://github.com/AADavin/ZOMBI/blob/master/Images/TCyano.png)
![](https://github.com/AADavin/ZOMBI/blob/master/Images/LCyano.png)


## Simulating the Species Tree

To begin, let us compute a Species Tree using

`python3 Zombi.py T ./Examples/Tutorial2/SpeciesTreeParameters.tsv EmpiricalRates`

In this example, we simulated 50 species

## Simulating the Genome

This might take a few minutes. Simply run:

`python3 Zombi.py G ./Examples/Tutorial2/GenomeParameters.tsv EmpiricalRates`

Please, notice several things:

1. The rates of D, T and L are sampled (with replacement) from the file provided, in this case, from a Cyanobacteria dataset. 
2. The parameter SCALE_RATES is equal True. This **divides** the provided rates by the crown length of the tree and makes comparable the Family rates and the estimated rates by **ALE undated**
3. In the default example, all the extensions are set to 1, meaning that every event affects genes individually (something assumed by ALE). 
4. Originations, Transpositions and Inversions are in the default example set to 0. If you provide a given rate to those events, please bear in mind that the rates will be genome-wise

