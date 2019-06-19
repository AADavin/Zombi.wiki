Zombi is a model with many different parameters and one can easily wonder how to estimate realistic rates for the different types of events.

This problem, however, does not have an easy answer. The literature in this area is very rich since **Zombi** models processes that go from the extinction and appearance of new species to the substitution in the DNA. So far, there is no single piece of software that can be used to estimate all rates at once. However, most of the times you use **Zombi**, you will most likely focus on a specific phylogenetic aspect and you only have to deal with the most relevant rates. 

For example, in example 1 we want to simulate a dataset that can be used as a benchmark for molecular clock studies. In this case, we just wanted to simulate some genes that can act reliably as markers for the species tree, so we made the gene trees to reproduce perfectly the topology of the species tree by simply setting the rates of all Genome level events to zero. Although this is not "realistic", in our case this is everything we need, since once we perform analysis like this in real life we will use markers that have to evolve along the species tree. We did spend some time looking at the time scale of the tree to get the scaling parameter right since this controls the number of substitution taking place per unit of time, the most relevant part of a molecular clock analysis. 

if you are not convinced yet, I point you out to some of the most relevant paper I know of regarding the estimation of the event rates for the different kind of events.

Here we give you some references to the literature and give you some hints. 

**Species level**

Estimation of Speciation and Extinction rates. For a very detailed discussion of the problems, methods and different existing approach in the field please check:

[Estimating Speciation and Extinction Rates for Phylogenies of Higher Taxa](https://academic.oup.com/sysbio/article/62/2/220/1668573)

Besides serving as a very good introduction to the field, the paper provides several estimates of real datasets.

You can also check this:

[Phylogenetic estimates of speciation and extinction rates for testing ecological and evolutionary hypotheses](https://www.cell.com/action/showPdf?pii=S0169-5347%2813%2900230-9)

**Genome level**

Estimation of Duplication, Loss and Transfer rate -> ALE can be used to estimate the rates of these events. However, bear in mind that the units of **ALE** and **Zombi** differ: ALE estimates gene family-wise rates, while Zombi uses genome-wise rate. A broad approximation between the two can be obtained by multiplying the mean ALE-inferred rate computed over N families by the number of families in the simulated genome.

Estimation of Inversion rates-> 

Estimation of Transposition rates ->

Estimation of Origination rates-> The software Count

**Sequence level**

Use of the Scaling parameter ->


Want to discuss more on this? Do not hesitate to send me an email:









