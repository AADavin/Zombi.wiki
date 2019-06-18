Zombi is a model with many different parameters and one can easily wonder how to estimate realistic rates for the different types of events.

This problem, however, does not have an easy answer. The literature in this area is very rich since Zombi models processes that go from the extinction and appearance of new species to changes in the substitution in the DNA. So far, there is no single piece of software model that can be used to estimate all rates at once. However, most of the times you use Zombi, you will most likely focus on a specific phylogenetic aspect and you only have to deal with the most relevant rates. 

For example, in example 1 we want to simulate a dataset that can be used as a benchmark for molecular clock studies. In this case, we just wanted to simulate some genes that can act reliably as markers for the species tree, so we made the gene trees to reproduce perfectly the topology of the species tree by simply setting the rates of all Genome level events to zero. Although this is not "realistic", in our case this is everything we need, since once we perform analysis like this in real life we will use markers that have to evolve along the species tree. We did spend some time looking at the time scale of the tree to get the Scaling parameter right since this controls the number of substitution taking place per unit of time, the most relevant part of a molecular clock analysis. 

if you are not convinced yet, I point you out to some of the most relevant paper I know of regarding the estimation of the event rates for the different kind of events.

Here we give you some references to the literature and give you some hints. 

**Species level**

Estimation of Speciation and Extinction rates -> 

**Genome level**

Estimation of Duplication, Loss and Transfer rate -> ALE

**Sequence level**



