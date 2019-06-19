# UNDER CONSTRUCTION

Zombi is a model with many different parameters and one can easily wonder what rates can be sensible to use for the different types of events.

This problem, however, does not have an easy answer. The literature in this area is very rich since **Zombi** models processes that go from the extinction and appearance of new species to the substitution in the DNA. So far, there is no single piece of software that can be used to estimate all rates at once. Besides, the parameters can change widely depending on what we are trying to simulate: we do not expect the same Lateral Gene Transfer rate in bacteria than in mammals, for example.

 However, most of the times you use **Zombi**, you will most likely focus on a specific phylogenetic aspect and you only have to deal with the most relevant rates in your study.

For example, in the [Example 1](https://github.com/AADavin/ZOMBI/wiki/Example-1:-Generating-data-to-test-Molecular-Clocks-inference), we want to simulate a dataset that can be used as a benchmark for molecular clock studies. In this case, we just wanted to simulate some genes that can act reliably as markers for the species tree, so we made the gene trees to reproduce perfectly the topology of the species tree by simply setting the rates of all Genome level events to zero. Although this is not "realistic", in our case this is everything we need, since once we perform analysis like this in real life we will use markers that have to evolve along the species tree. We did spend some time looking at the time scale of the tree to get the scaling parameter right since this controls the number of substitution taking place per unit of time which is what we need to know in a molecular clock analysis. 

In most scientific studies, navigating through the sea of parameters is more an art than a science: one needs to understand what are the most relevant factors and develop a good intuition on how those factors can influence or not the results of the experiment.

if you are not convinced yet, I point you out to some of the most relevant papers I know of regarding the estimation of the event rates for the different kind of events. 

## **Species level**

At the Species Level, we have only two parameters to estimate: Speciation (also called diversification) and Extinction rates. 

In Bacteria the speciation rate has been estimated to be 0.0020 (events per million years) and in archaeans (0.0014). See [Diversification rates and species richness across the Tree of Life](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5031659/pdf/rspb20161334.pdf)

In Mammals the speciation rate and the extinction rate has been estimated to be ~0.17 and ~0.12 (events per million years) respectively. See Tanja et al. 2012 (second paper in the reading list)

### Some readings

To start with a classic paper, I would recommend you to begin with

[The reconstructed evolutionary process](https://royalsocietypublishing.org/doi/10.1098/rstb.1994.0068)

For a very detailed discussion of the problems, methods and different existing approach in the field please check:

[Estimating Speciation and Extinction Rates for Phylogenies of Higher Taxa](https://academic.oup.com/sysbio/article/62/2/220/1668573)

Besides serving as a very good introduction to the field, the paper provides several estimates of real datasets.

For an estimation of the diversification rates acrros the Tree of Life:

[Diversification rates and species richness across the Tree of Life](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5031659/pdf/rspb20161334.pdf)

You can also check this:

[Phylogenetic estimates of speciation and extinction rates for testing ecological and evolutionary hypotheses](https://www.cell.com/action/showPdf?pii=S0169-5347%2813%2900230-9)

**Genome level**

Estimation of Duplication, Loss and Transfer rate -> ALE can be used to estimate the rates of these events. However, bear in mind that the units of **ALE** and **Zombi** differ: ALE estimates gene family-wise rates, while Zombi uses genome-wise rate. A broad approximation between the two can be obtained by multiplying the mean ALE-inferred rate computed over N families by the number of families in the simulated genome.

A relevant reading can be:

Estimation of Inversion rates-> 

Estimation of Transposition rates ->

Estimation of Origination rates-> The software Count

**Sequence level**

Use of the Scaling parameter ->


Want to discuss more on this? Do not hesitate to send me an email:









