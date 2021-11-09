Welcome to the Monarchs wiki!

The goals of the project are: 
Identifying differentiated regions between residents and migrants using Fst, and genetic elements within these regions.
Identify the genetic elements present in these regions and how they might affect the migrant and resident phenotypes.
Find patterns of genetic diversity between resident and migrant monarch butterfly populations.


(Optional) If time permits, determine if it is the same genomic regions that differentiate between residents in other island populations and North American migrant populations.


3.1 Getting familiar with the data (Everyone)
To start the project, a literature review on the background of the project has to be conducted. This includes reading papers and articles on Monarch butterflies, their migration patterns and, the genetic differences between the different types of Monarchs in North America.
After going through the literature, the data provided by Venkat and his group has to be studied extensively so we know what kind of data we are dealing with and the analyses we can use with the given dataset.
As the analyses might be computationally intensive and the dataset can be large, we have to set up Uppmax to run all our jobs, instead of using our personal computers. An Uppmax project was granted to us by the PI Niclas Backström. A project folder was set up by the client with all the data to be used.

3.2  Extraction and annotation of features
Venkat and his research group have prepared a comma separated file with the calculated genetic differentiation over the genome measured in Fst (measure of population differentiation) between migrant and resident monarch butterflies over the whole genome. 
        3.2.1 Obtain interesting windows (Everyone)
    The first thing we need to do is to find the regions with the highest genomic diversity     (highest Fst) between residents and migrants. 
        3.2.2 Identify location (Everyone)
    We will then extract these interesting regions into a new file. We also have to check     whether these regions fall in the same chromosomal region for most, if not all the     populations.
We will divide the chromosomes between us so that we break down the computation into smaller parts.
        3.2.3 Structural annotation - find differences or patterns (Ella)
    If the highly differentiated regions are located in the same chromosomal region,         which we suspect they will be, we will use MUMMER to find structural differences     between migrant and resident monarchs, such as inversions, transposable         elements, ingressions or translocations. 
        3.2.4 Functionality (Heidi)
    We will also find genes in this region by Blasting against the provided genome         annotation, and interpret their functional effect on the difference between resident     and migrating monarch butterflies.
3.3  Genetic diversity (Harshal)
Lastly, the genetic diversity of the regions of interest found in the genomes (from Step 3.2) of the different populations has to be investigated to be able to reach the goal of the project. This will be done by first examining the genome annotation made in the previous part of the project, trying to figure out which genes that are present in the region, and if there are any structural variations of the genes between the different butterfly populations in the study. Measures of genetic diversity, like Tajima’s Estimator (π) and Watterson’s theta (θ) will be calculated to be able to understand and reason more about the genetic diversity between the populations. From these estimators, we can calculate Tajima’s D which can tell us whether the population is under selection.
