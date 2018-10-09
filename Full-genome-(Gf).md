
###  Gf - Full genome (Gf)

This model accounts for both genes and intergenic regions, each of them with defined lengths. The most important with the basic mode (G) is how the extension of the event is selected. To better understand this, let us look at the figure below. Here we have an example of a genome with 5 genes and 5 intergenic regions. Their respective lengths are in the tables on the right. For the sake of clarity, you can see also a linear version of the genome.

[gffigure1]: https://github.com/AADavin/Zombi/blob/master/Images/GfFigure1.png "Figure 1"
![alt text][gffigure1]

Blablbalba

[GfC]: https://github.com/AADavin/Zombi/blob/master/Images/GfC.png "Translocations"
![alt text][GfC]

[GfO]: https://github.com/AADavin/Zombi/blob/master/Images/GfO.png "Originations"
![alt text][GfO]

[GfI]: https://github.com/AADavin/Zombi/blob/master/Images/GfI.png "Inversions"
![alt text][GfI]

[GfT]: https://github.com/AADavin/Zombi/blob/master/Images/GfT.png "Transfers"
![alt text][GfT]

[GfD]: https://github.com/AADavin/Zombi/blob/master/Images/GfD.png "Duplications"
![alt text][GfD]

[GfL]: https://github.com/AADavin/Zombi/blob/master/Images/GfL.png "Losses"
![alt text][GfL]



The mean length of the intergene region is controlled by the parameter length INTERGENE_LENGTH. When the simulation starts, the genome is created with a number of genes equals to INITIAL_GENOME_SIZE. There is also an equal number of intergene regions. The size of each is determined by sampling from a Dirichlet distribution with k = INITIAL_GENOME_SIZE and multiplied by k * INTERGENE_LENGTH.

