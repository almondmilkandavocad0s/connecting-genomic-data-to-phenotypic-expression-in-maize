# Connecting Genomic Data to Phenotypic Expression in Maize
This is a capstone group project for the Data Mining course CSCE 874 at UNL. There were 4 team members. My contribution in this project lies in data shaping using techniques like binarization, and discretization. Then I used association rule mining to predict maize yield by connecting maize's phenotypic characters such as cob length, mass, ear length, etc., and the available gene expressions.
### Notes:
```
While this is a group project, I belive I have contributed a substantial amount of work from my side. Therefore, this documentation covers relevant content that constitute as my contributions to this project, which counts toward my final grade.
All code in Python was written using Jupyter Notebook for ease of development, docmenting knowledge, and testing. 

Breakdown of contribution: 

- Parts of the documentation that address the broad scope of the project is taken from final presentation that is part of team work. 

My whole contribution were on : 

- Tasks related to data shaping and cleaning of Genotypic and Phenotypic data sets(as part of association rule mining related Python library). 

- All things related to Itemset Generation and Association Rule Mining between Genotypic and Phenotypic data. 

```

## Repo File Structure
### **[folder]** `~/./code`

**association_geno_pheno.ipynb** – Association rules Mining code for Phenome and GenomeTraits

**geno_Pheno_yield_binarized.ipynb** – Code that joined the genome dataset of 90,000 markers and Phenome’s yield related traits and binarizes the combined data

**genotypic_Associations.ipynb** – Code that performs the association mining on Genotypic dataset

**phenotypic_discrete.ipynb** – discretizes the phenotyopics data that is quantitative

**Phenotypic_Associations.ipynb** – Association mining on Phenotypic traits.

### **[folder]** `~/./results` 

Due to the huge size of the raw dataset and the cleaned data set, only the results of `Association Rule Mining` and the mined `Frequent Itemsets` are available in this repository, under this folder

### **[folder]** `~/./output_screenshots`

Further, if need be to dive right into the results, they can be found inside this folder 

### If you'd like to
- read the **initial poposal** 👉🏼 [Project Proposal](maizeTeam_project_proposal.pdf)
- skim through the **final presentation** 👉🏼 [Final Presentation](final_presentation.pptx)

## Project Documentation 
