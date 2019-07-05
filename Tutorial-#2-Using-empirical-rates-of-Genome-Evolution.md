
A frequent question when using Zombi can be: what rates should I use? Zombi is a parameter rich model capable of simulating processes very diverse.

In this tutorial, we will use the **Gm** mode to generate genomes that have evolved according to empirical rates of evolution estimated from a real dataset of Cyanobacteria (from [Davin et al 2018](https://www.nature.com/articles/s41559-018-0525-3)) The rates can be found [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/CyanoRates.tsv). You can try as well with rates of evolution inferred in Archaea (from the same paper), using the rates [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/ArchaeaRates.tsv).

***

## Introduction

Current models of probabilistic inference can estimate family-wise rates (in opposition to genome-wise rates used normally by Zombi) of evolution. One of these methods is [ALE](https://github.com/ssolo/ALE), an algorithm that is able to estimate Duplication, Transfer and Loss rates of a gene family by reconciling Gene Trees and Species Tree, and accounting for the uncertainty existing in the Gene Trees. In from [Davin et al 2018](https://www.nature.com/articles/s41559-018-0525-3) we estimated those rates for different datasets. Here you have the rates of these events in Cyanobacteria. The original dataset contains 40 genomes and 10754 families.

![](https://github.com/AADavin/ZOMBI/blob/master/Images/DCyano.png)
![](https://github.com/AADavin/ZOMBI/blob/master/Images/TCyano.png)
![](https://github.com/AADavin/ZOMBI/blob/master/Images/LCyano.png)

We will simulate a dataset with Zombi in which the gene family rates are sampled from those empirical distributions.

## Simulating the Species Tree

To begin, let us compute a Species Tree using

`python3 Zombi.py T ./Examples/Tutorial2/SpeciesTreeParameters.tsv EmpiricalRates`

In this example, we simulated 40 species

## Simulating the Genome

This might take a few minutes. 

Inspect the ./Examples/Tutorial2/GenomeParameters.tsv file with a text editor and make sure that in the field:
RATE_FILE there is the complete path to the file ./Tutorials/Tutorial2/CyanoRates.tsv

Then, just run:

`python3 Zombi.py Gm ./Examples/Tutorial2/GenomeParameters.tsv EmpiricalRates`

Please, notice several things:

1. The rates of D, T and L are sampled (with replacement) from the file provided, in this case, from a Cyanobacteria dataset. 
2. The parameter SCALE_RATES is equal True. This **divides** the provided rates by the crown length of the tree and makes comparable the Family rates and the estimated rates by **ALE undated**
3. In the default example, all the extensions are set to 1, meaning that every event affects genes individually (something assumed by ALE). 
4. Originations, Transpositions and Inversions are in the default example set to 0. If you provide a given rate to those events, please bear in mind that the rates for those events will still be genome-wise

## Gene families in Zombi

To get the family rates of each simulated gene family simply go to 

`EmpiricalRates/Genomes/G/Family_rates.tsv`

The rates are adjusted to the length of the simulated tree