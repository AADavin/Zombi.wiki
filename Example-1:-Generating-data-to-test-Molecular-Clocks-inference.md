# UNDER CONSTRUCTION


In this example, we show how **Zombi** can be used to generate data to test the reliability of Molecular Clock analyses. You can use the parameters files found in the folder Examples/Example1

To begin, let us compute a Species Tree using

`python3 Zombi.py T ./Examples/Example1/SpeciesTreeParameters.tsv ./MC_test`

This generates a Complete Tree, i.e. a tree with dead lineages and extant clades too.
You can inspect the file "SpeciesTreeParameters" and check a few things. We set the SEED to 237 (to make the example reproducible) and we change the STOPPING_RULE to 1, to make the total time 1000. 

You can paste this tree in any TreeViewer (I personally use SeaView) 

Then, we will simulate some sequences evolving along the tree. We want to use good markers of the Species Tree. For that reason, we are going to simulate a genome in which no events are taking place. We will simulate a single gene tree reproducing the same topology of the Species Tree

`python3 Zombi.py T ./Examples/Example1/SpeciesTreeParameters.tsv ./MC_test`

You can see that we changed a few things in the file GenomeParameters.tsv

We set the event rates to 0 in all cases, meaning that no events occur in those genomes
Then, we set the genome size to 1. A single gene is simulated

Finally, we want to simulate the sequence evolving under the gene tree. But we want to make things harder for the Molecular Clock. What happens if, for example, the gene is evolving way quicker in the branches leading to one of the subtending clades?

To test that you can 













UNDER CONSTRUCTION