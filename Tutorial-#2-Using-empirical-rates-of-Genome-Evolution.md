# UNDER THE CONSTRUCTION

In this tutorial, we will use the **Gm** mode to generate genomes that have evolved according to empirical rates of evolution, in this case, Duplication, Transfer and Loss rates estimated in a dataset of Cyanobacteria.  The rates were computed using ALEml undated using the CPPs in [Davin et al 2018](https://www.nature.com/articles/s41559-018-0525-3) and can be found [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/CyanoRates.tsv). You can try as well with rates of evolution inferred in Archaea (from the same paper), using the rates [here]([here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/ArchaeaRates.tsv)):

The Gm mode allows the user to use family-wise rates for events of Duplication, Transfer and Loss. These rates can be estimated using programmes such as [ALE](https://github.com/ssolo/ALE)

***

## Simulating the Species Tree

To begin, let us compute a Species Tree using

`python3 Zombi.py T ./Examples/Tutorial2/SpeciesTreeParameters.tsv EmpiricalRates`

We simulated a Species Tree with a total length of 1. This is important!

## Simulating the Genome

Now, let us simulate a set of markers that we will use to infer the Extant Tree

In this case we are only interested in simulating those genes that are potential markers for phylogenies. We set  most genomes event rates to 0, except for transfers (which is the one we are interested to study!)

We will simulate 100 individual gene markers, so I set the INITIAL_GENOME_SIZE to 100.

It is important to remember that the rates are measured in mean number of events per unit of time **per genome**, but very often we want to think about the number of events per gene family. I will set a very high transfer rate so that every gene (on average) has been transferred at least once.

If the genome was composed
The crown age is 2.112

S We will make the genes evolving in this genome are under a very high rate of transfers. We want that every gene has a approximately a transfer rate of 10

 as frequent as the 1/10 of speciation events. Given that we have 100 genes in our genomes and that the Speciation rate was set to 1, we will set the transfer rate to 10.

We set the rate of replacement transfer to 1, meaning that all transfers are replacement transfers 

`python3 Zombi.py G ./Examples/Tutorial2/GenomeParameters.tsv TRANSFER_test`

## Simulating the Sequence

`python3 Zombi.py S ./Examples/Tutorial2/SequenceParameters.tsv TRANSFER_test`

## Bonus. Can we still recover the LGT tree

***

To know more about this subject, a strongly recommended reading is "[Dealing with incongruence in phylogenomic analyses](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2607408/pdf/rstb20080144.pdf)"

