# UNDER CONSTRUCTION

In this example, we show how **Zombi** can be used to generate data to test the reliability of Molecular Clock analyses. You can use the parameters files found in the folder Examples/Example1

## Simulating the Species Tree

To begin, let us compute a Species Tree using

`python3 Zombi.py T ./Examples/Example1/SpeciesTreeParameters.tsv ./MC_test`

This generates a Complete Tree, i.e. a tree with dead lineages and extant clades too.
You can inspect the file "SpeciesTreeParameters" and check a few things. We changed the STOPPING_RULE to 1, to make the total time 100, from the initial genome to the leaves. 

You can see this tree (in Newick format) in any TreeViewer (I personally use [SeaView](http://doua.prabi.fr/software/seaview), which I strongly recommend). This is what I have:

![Complete Tree](https://github.com/AADavin/ZOMBI/blob/master/Images/Example1Tree.png)

You can see that many lineages do not make until the present time

Another thing to notice is that the total branch length of this tree from the root to the leaves is < 100. Why is it? The reason is that part of the simulation takes place before the first speciation event (and SeaView does not recognize the branch length that comes before the root). If you want to get the total age of this tree from the leaves to the roots, we can inspect the file Events.tsv. There we see that the first speciation event occurs at 7.93. The total age of the Crown group in this example is then 100 - 7.93 = 92.07

## Simulating the (a very simple) Genome

Then, we will simulate some sequences evolving along the tree. We want to use good markers of the Species Tree. For that reason, we are going to simulate a genome in which no events are taking place. We will simulate a single gene tree reproducing the same topology of the Species Tree

`python3 Zombi.py G ./Examples/Example1/GenomeParameters.tsv ./MC_test`

You can see that we changed a few things in the file GenomeParameters.tsv

We set the event rates to 0 in all cases, meaning that no events occur in those genomes. Then, we set the genome size to 1. A single gene is simulated. 

Now we can inspect the folder G/Gene_trees/

We find two files, corresponding to the complete version of the gene tree and the pruned version

The file 1_completetree.nwk contains a gene tree that matches perfectly the topology (and branch length) of the species tree

The file 1_prunedtree.nwk contains the same tree but the extant lineages have been pruned

## Simulating the Sequence

Finally, we want to simulate the sequence evolving under the gene tree. But we want to make things harder for the Molecular Clock. What happens if, for example, the gene is evolving way quicker in the branches leading to one of the subtending clades?

To test that you can 













UNDER CONSTRUCTION