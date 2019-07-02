# Under construction

###  Gm - Family-wise rates (Gm)

This model allows the user to use gene family rates for events of duplication, transfer and loss, instead of genome-wise rates. The main advantage of this mode is that there are some pieces of software that can be used to estimate these rates in real datasets. You can see more about this in the Tutorial #2, where we simulate genomes using D, T and L rates inferred from a real dataset of Cyanobacteria. You can find inferred rates from Archaea too using the rates found [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/ArchaeaRates.tsv=290x)

## What is the difference between gene-family rates and genome-rates?

In the basic mode G, the frequency of events is controlled using genome-wise events. For instance, let us say that, in the basic mode G, the Duplication rate is set to 1 and the Loss rate is set to 0.5. All the other rates are set to 0. The extension parameter for both Duplications and Losses is set to 1 (one gene affected per event). This gives a total rate of 1.5. For a given branch, the occurrence time of the next event is computed by sampling a number from an exponential distribution with lambda = 1 / 1.5. The specific event is sample according to the rate (duplication are twice as likely than losses) and it will affect a single gene randomly chosen

In the Gm mode, some of the events (D, T, L) can use gene family rates. Let us look at the next genome and the correspoding rates of its different Gene Families

![Example Gm](https://github.com/AADavin/ZOMBI/blob/master/Images/GmExample.png)

As you can see, it contains 6 genes from 3 different Gene Families. To compute the occurrence time of the next event, Zombi performs a weigthed sum over all the genes in the genome and then samples from an exponential distribution. The effective rate in this example is 23 (1 for the yellow gene, 12 for the red genes and 10 for the blue genes).

If in this example, the origination rate is set to 2, the effective rate to compute the next event would be 25, since Originations use still genome-wise rates.

Think carefully what rates you are using because it can make a big differences from not having enough events or having too many!

***

Extensions: If the extension parameter of an event is set to 0, the probability of an event affecting a region of the genome is computed 


**Family_rates.tsv**

In the G folder, a file containing 4 columns corresponding to the name of the gene family, the duplication rate, the transfer rate and the loss rate. All of those rates are **gene-family rates**

