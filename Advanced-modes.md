## Advanced modes  

### Advanced modes for simulating species tree

#### Mode Tb - Branch-wise extinction and speciation rates

In this model, speciation and extinction rates are specific for each branch. Each time one new lineage emerges, a new value for
its extinction and speciation rates its sampled from a user defined distribution (uniform, normal or lognormal). The difference with the previous model
it is that rates are independently sample each time a new lineage emerge.

#### Mode Tp - Fine control of population

This model allows the user to fine control the size of the population

### Advanced modes for simulating genomes

#### Mode Gb - Branch-wise genome rates

In this model, genome event rates are specific for each branch of the species tree. Each time one new lineage emerges, a new value for
its genome events rates its sampled from a user defined distribution (normal or lognormal), in which the mean corresponds
to the value of the parent branch and the variance to the branch length

#### Mode Gu - User control of genome rates

This model allows the user to fine control the genome rates

### Advanced modes for simulating sequences

#### Mode Sb - Branch-wise sequence rates