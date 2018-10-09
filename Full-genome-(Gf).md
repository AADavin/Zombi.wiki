
###  Gf - Full genome (Gf)

This is a model that considers also the intergenic regions. For now, the model is quite simple. Between each couple of genes, there is a region of variable size (controlled by the parameter INTERGENIC_LENGTH). Gene families are also given a certain length (that it is constant through time). 

Origination of new genes can take place only in the intergenic regions. The probability of an origination taking place in a given region it is proportional to the length of it.

When an event takes place the length of the same is determined by a number sampled from a geometric distribution (as usual) and **multiplied** by the parameter EXTENSION_MULTIPLIER. This number gives the total region covered by the event (with some caveats, because genes covered only partially by the total length of the event are affected at their full length)

For example. Let us say that we are making evolve the genome in the figure below.


[genomeintergenes]: https://github.com/AADavin/Zombi/blob/master/Images/GenomeIntergenes.png "GenomeIntergenes"
![alt text][genomeintergenes]

Every time that Zombi does an event, it first chooses a gene. Let us say that in this case the chosen one is the gene A, and the event is an inversion. Then Zombi samples a number from a geometric distribution specific for each different event. We obtain that a 2 when sampling from the geometric distribution and the EXTENSION_MULTIPLIER is 100. This means that a region of 200 nucleotides is inverted. Let us see what Zombi does, in two possible scenarios:

1. First, it selects a random position of the gene (using a uniform distribution), and then it starts counting clockwise. Let us say, for the sake of the argument, that the chosen position = 100. This means that the inversion event would go as far as 100 nucleotides in the region #2 (100 nucleotides to reach the end of the gene, 100 more in the intergenic region). As you can see in the table, the region is 300 nucleotides long, so the event wouldn't affect the gene B. The final result is that: 
* The gene A is **fully** inverted. This means that, even if the event starts arbitrarily in a random position within the gene, the event affects the full sequence.
* 100 nucleotides are subtracted from region 2 and added to region 1

2. It goes to a random position of the gene, this time in the position 150. The number sampled is 5. The total region affected is 5 * 100 = 500. The event covers the 50 nucleotides to reach the end of the gene, then the 300 from the intergenic region. If the gene B is 200 nucleotides long, the total region affected by the event would be the full gene A,2 and the full gene B

**What about the other events?** 

They are detailed here:

* **Translocations**: The affected region is computed as in the case of inversions. The translocation can only be inserted in an intergenic region. For example, if the segment A,2,B could be translocated to 4. This means that 4 is split into two new intergenic regions (one now between A and D and the second one between B and C). The remaining regions 1 and 3 are fused into the same one.

* **Transfers**: They work the same way that translocations (but in different genomes!)

* Duplications: ...


* **Losses**: There are two kinds of losses, something that can be controlled with the parameter PSEUDOGENIZATION.
The first kind removes the genes and intergenic regions affected, diminishing this way the total size of the genome.
The second kind removes also the genes, but the total length of the affected sequence (including genes and intergenes) becomes part of the surrounding intergenic region. 
For instance, if the region B,3,C is lost and pseudogenized, the result will be a very large intergenic region between A and D of 1100 nucleotides

