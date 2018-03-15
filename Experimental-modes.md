## Experimental modes  

The experimental modes are not ready to use yet

### Experimental modes for simulating species tree

#### Mode Ta - Autocorrelation of extinction and speciation rates

In this model, speciation and extinction rates are specific for each branch. Each time one new lineage emerges, a new value for
its extinction and speciation rates its sampled from a user defined distribution (normal or lognormal), in which the mean corresponds
to the value of the parent branch and the variance to the branch length

#### Mode Ti - Preparing SimuLyon with an input tree by the user 

This model allows the user to input a species tree

### Experimental modes for simulating genomes

#### Mode GT - Simultaneous evolution of species tree and genomes

This models simulates simulatenously the evolution of the species tree and the evolution of genomes

#### Mode Ga - Autocorrelation of genome rates

In this model, genome event rates are specific for each branch of the species tree. Each time one new lineage emerges, a new value for
its genome events rates its sampled from a user defined distribution (normal or lognormal), in which the mean corresponds
to the value of the parent branch and the variance to the branch length

#### Mode Gs - Selection model genome rates

This model allows the user to take into account the importance of genes

### Experimental modes for simulating sequences

#### Mode Sa - Autocorrelated sequence rates
#### Mode Sf - Family-wise sequence rates
#### Mode Su - User control of sequence rates   
