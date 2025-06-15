# Connecting Genomic Data to Phenotypic Expression in Maize
This is a capstone group project for the Data Mining course CSCE 874 at UNL. There were 4 team members. My contribution in this project lies in data shaping using techniques like binarization, and discretization. Then I used association rule mining to predict maize yield by connecting maize's phenotypic characters such as cob length, mass, ear length, etc., and the available gene expressions.

```
Notes:
This documentation addresses the contributions by me to the final project as part of my final grade. 

All code in Python was written using Jupyter Notebook for ease of development and testing.
```

### Repo File Structure
**`~/./code`**

**association_geno_pheno.ipynb** – Association rules Mining code for Phenome and GenomeTraits

**geno_Pheno_yield_binarized.ipynb** – Code that joined the genome dataset of 90,000 markers and Phenome’s yield related traits and binarizes the combined data

**genotypic_Associations.ipynb** – Code that performs the association mining on Genotypic dataset

**phenotypic_discrete.ipynb** – discretizes the phenotyopics data that is quantitative

**Phenotypic_Associations.ipynb** – Association mining on Phenotypic traits.


Due to the huge size of the raw dataset and the cleaned data set, only the results of `Association Rule Mining` and the mined `Frequent Itemsets` are available in this repository, under the folder `~/./results`. 

Further, if need be to dive right into the results, they can be found inside the folder `~/./output_screenshots`