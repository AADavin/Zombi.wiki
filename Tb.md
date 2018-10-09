### Tb Mode - Branch-wise extinction and speciation rates

`python3 Zombi.py Tb ./Parameters/SpeciesTreeParameters.tsv ./Output_folder`

In this mode, speciation and extinction rates are specific for each branch. Each time one new lineage emerges, a new value for its extinction and speciation rates its sampled from a user-defined distribution (uniform, normal or lognormal).