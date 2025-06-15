# Connecting Genomic Data to Phenotypic Expression in Maize
This is a capstone group project for the Data Mining course CSCE 874 at UNL. There were 4 team members. My contribution in this project lies in data shaping using techniques like binarization, and discretization. Then I used association rule mining to predict maize yield by connecting maize's phenotypic characters such as cob length, mass, ear length, etc., and the available gene expressions.
### Notes:
```
While this is a group project, I belive I have contributed a substantial amount of work from my side. Therefore, this documentation covers relevant content that constitute as my contributions to this project, which counts toward my final grade.
All code in Python was written using Jupyter Notebook for ease of development, docmenting knowledge, and testing. 

Breakdown of contribution: 

- Parts of the documentation that address the background, goals, and defining the broad scope of the project is taken from final presentation that is part of team work. 

My whole contribution were on : 

- Tasks related to data shaping and cleaning of Genotypic and Phenotypic data sets(as part of association rule mining related Python library). 

- All things related to Itemset Generation and Association Rule Mining between Genotypic and Phenotypic data. 

```

## Repo File Structure
### Remote Branch 
`'Main'` branch contains all things related to my contribution. Other branches belongs to respective members of project team. The following documentation only applies to content in this branch. 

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
### Background 
**Maize**
- One of the most important crops around the world; also, widely grown in Nebraska, USA (Go Huskers!)
- High genetic and morphological diversity
Potential improvements from genetic gains

**Maize Genetics**
- Model species; easy to generate data
- Plenty of public data
- Only part of the data is well explored
- Can be apply to other species

_Stitzer, M.C. and Ross‐Ibarra, J. (2018)_

<center>
    <img src="./assets/maize.jpg" alt="maizer" style="width:300px; height:200px;"/>
    <p>
        Britannica, The Editors of Encyclopaedia. "Corn". <br>
        <a href="https://www.britannica.com/plant/corn-plant">Encyclopedia Britannica, 3 Apr. 2020</a>,. Accessed 27 April 2021.
    </p>
</center>

**Central issues**
- What genetic backgrounds do the population have? 
- What is the genetic architecture that controls an RNA expression profile and the variation of phenotypic value? 
- Identify the relationship between genes and phenotypic traits of maize.
- Increase food stability worldwide.

### Data Set

Data sourced from the following resources 
* <a href = "https://www.panzea.org/">Panzea Project</a>
* Goodman-Buckler panel (a collection of usually 282 maize inbred lines)
    * Genotype Markers 
        * 83 million genetic markers across maize genome
    * Phenotype traits 
        * Mean values and standard deviations of 21 agronomy traits (Hung, et al. 2012)
        * E.g., flowering, height & Development, inflorescence, leaf morphology, seed and yield
    * RNA expression levels

```
A Genetic Marker is a gene or a DNA sequence with a known location on a chromosome that can be used to identify indivisuals or species. It can be described as the variation among the population. 
```
<center>
    <img src="./assets/dogma.png" alt="maizer" style="width:300px; height:200px;"/>
</center>

### Problem Definition
The **inputs** to this problem are three sets for each maize inbred line `{L1, L2, L3, …, Ln}`:
* `G = {G1, G2, …, Gg}` where `‘Gg’` is a vector representing allele states of the SNPs for a given line.
* `E = {E1, E2, …, Ee}` where `‘Ee’` is a vector containing the expression levels per gene for a given line.
* `P = {P1, P2, …, Pp}`, where `‘Pp’` is a vector of ‘p’ phenotypic traits for the given line.

The outputs are as follows:
* A filtered dataset which is easy to process. **(Objective 1)**
* A set of association rules that indicate which genetic markers contribute to the phenotypic variation. **(Objective 2)**

### Dataset Preprocessing  
#### GENOME DATA 
Problem with genotypic data:
* Is in complex format
* Has irrelevant information
* Has missing data
* Has ambiguous genotypes (heterozygosity and bad quality)
* Multi-allelic sites are rare
* Filtration applied:
* 0 heterozygosity
* No missing data
* Biallelic sites only

Before preprocessing: **83 million** attributes in total <br> 
After preprocessing: **90,350** attributes in total <br> 

Genome Header <br>
S1: chromosome 1 (a DNA sequence) <br>
804553: the 804553rd location of the chromosome

![alt text](assets/image-1.png) 


#### PHENOME DATA 
* Removed instances with missing data and unwanted features  
* Dimension: 247 rows x 46 columns
* Discretized Phenome dataset => bin sizes of 3 to mine relationships among the  yield related phenotypic traits

![alt text](assets/image-2.png)

### Correlation Matrix 
Phenotypic Correlations is shown here <br> 
![alt text](assets/image-3.png)

### Association Analysis

#### GENOME DATA
Performed Association Analysis on the Genome Dataset to examine association among several SNP markers. Genome dataset binarization to feed into the `‘apriori’` function from `’mlxtend’` python library. <br> 

![alt text](assets/image-4.png)

**OUTPUT:** Frequent item sets generation <br>

* with _min_support = 0.40_
![alt text](assets/image-5.png)

* with _min_support = 0.46_
![alt text](assets/image-6.png)

**OUTPUT:** Association Rule Generation <br>
_min_confidence = 0.9_ <br>
_416 Rules_ generated on itemset with min_support = 0.46 <br>
![alt text](assets/image-7.png)

**Some sample association rule mining of SNP markers in genome data**

_1 itemset_
![alt text](assets/image-8.png)

_2 itemsets_
![alt text](assets/image-9.png)

_3 itemsets_
![alt text](assets/image-10.png)

_4 itemsets_
![alt text](assets/image-11.png)

#### PHENOME DATA
* Performed binarization on the discretized phenome dataset
* Binarization on quantitative dataset
* Removed unwanted columns in association like ’Standard Error’ values 
* Dimension after feature reduction 247 rows x 23 columns
* After binarization the dimensions of the dataset is 247 rows x 315 columns 
<br>

![alt text](assets/image-12.png)

**OUTPUT:** Frequent item sets generation <br>
* with _min_support = 0.30
![alt text](assets/image-13.png)

* with _min_support = 0.38_
![alt text](assets/image-14.png)

**OUTPUT:** Association Rule Generation <br>
_min_confidence = 0.9_ <br>
_1040 Rules_ generated on itemset with min_support = 0.30 <br>
![alt text](assets/image-15.png)

**Some sample association mining of features pertaining to medium yield of maize plants**

_1 itemset_
![alt text](assets/image-16.png)

_2 itemsets_
![alt text](assets/image-17.png)

_3 itemsets_
![alt text](assets/image-18.png)


### Meaningful Gene Expression in Maize

* Maize has uniquely complicated gene regulatory features 
    * Transposable Elements
    * Chromatin Binding Sites
* Translating these values into meaningful phenotypic characteristic prediction * is difficult without further data about transcription regulation
* Significant steps have been made in literature towards such research * (Anderson, Peng)
* Much of the key information from this dataset derives from sparse values * (such as strain specific SNPs) 

### Final Summary 
* Examined Genotype and Phenotype data for 282 lines of Maize from the Panzea project's dataset.
* Cleaned 83 million SNPs to 90 thousands
* Discretized phenotype data for simplified association
* Found basic correlations and associations between phenotypes
* EarMass, CobbLength, EarWidth --> TotalKernelWeight
* Identified seven potential subpopulations within the genomic data using * hierarchical clustering


### Cited Work 

Anderson, S.N., Stitzer, M.C., Zhou, P., Ross-Ibarra, J., Hirsch, C.D. and Springer, N.M. (2019) Dynamic patterns of transcript abundance of transposable element families in maize. BioRxiv. https://doi.org/10.1101/668558 <br> 

Flint-Garcia SA, Thuillet AC, Yu J, Pressoir G, Romero SM, Mitchell SE, Doebley J, Kresovich S, Goodman MM, Buckler ES. Maize association population: a high-resolution platform for quantitative trait locus dissection. Plant J. 2005 Dec;44(6):1054-64. doi: 10.1111/j.1365-313X.2005.02591.x. PMID: 16359397. <br>

Odong, T.L., van Heerwaarden, J., van Hintum, T.J.L., van Eeuwijk, F.A. and Jansen, J. (2013), Improving Hierarchical Clustering of Genotypic Data via Principal Component Analysis. Crop Science, 53: 1546-1554. https://doi.org/10.2135/cropsci2012.04.0215 <br>

Peng Y, Xiong D, Zhao L, Ouyang WZ, Wang SQ, Sun J, Zhang Q, Guan PP, Xie L, Li WQ, et al. Chromatin interaction maps reveal genetic regulation for quantitative traits in maize. Nat Commun. 2019;10:2632.
Stitzer, M.C. and Ross‐Ibarra, J. (2018), Maize domestication and gene interaction. New Phytol, 220: 395-408. https://doi.org/10.1111/nph.15350 <br>



