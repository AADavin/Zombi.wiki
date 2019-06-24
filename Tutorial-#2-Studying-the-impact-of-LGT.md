# UNDER THE CONSTRUCTION

Over the last decades, and especially since the first bacterial genomes were sequenced, there has been an increasing interest in Lateral Gene Transfers and how they impact our understanding of phylogenies. Lateral Gene Transfers introduce topological changes between the gene trees and the species tree, making harder the inference of the later.

In the search of good markers, biologists resort to genes that must have evolved following the species tree. Some good candidates are genes that are found in a single copy and that are universal to all the species in the dataset. This, however, does not guarantee that those genes have not been transferred!

In this tutorial, we will simulate a dataset containing genomes with supposedly good markers (meeting those two requirements) but which have been transferred between different lineages. We will see whether we can still recover the Species Tree in spite of the Lateral Gene Transfers

***

## Simulating the Species Tree

To begin, let us compute a Species Tree using

`python3 Zombi.py T ./Examples/Tutorial2/SpeciesTreeParameters.tsv TRANSFER_test`

We simulated a Species Tree with 50 living species (for that, we set STOPPING_RULE = 1). This creates a set of files that you can inspect going to the new folder ./TRANSFER_test/T

We will use a Speciation rate of 1 and an Extinction rate of 0.2

In real life, we try to retrieve the "Extant Tree" (./TRANSFER_test/T/ExtantTree.nwk), which is composed of the extant lineages and their ancestors

The resulting tree has a **total length of 2.112 units of time** from the root to the leaves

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

