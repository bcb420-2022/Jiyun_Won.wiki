__TOC__

------
Time estimated: 2 h; taken: 2 h; <br>
Week 4 Lecture 
------

==Objective==
* Further learn about data exploration process. 
* What is Identifier mapping? 

==Procedure/Result==
* Lecture Review 

===Data processing + Normalization===
* Get expression data 
```{r}
sfiles = getGEOSuppFiles('GSE84054')
fnames = rownames(sfiles)
# Read
ca125_exp = read.delim(fnames[1],header=TRUE,
 check.names = FALSE)
```
* Filter low count genes because low counts have little evidence for differential expression. 
* Could limit from producing meaningful biological signals and study. 
```{r}
# convert counts into cpm (counts per million) because edgeR package uses cpm 
cpms = cpm(ca125_exp[,3:22])
rownames(cpms) <- ca125_exp[,1]
# get rid of low counts 
keep = rowSums(cpms >1) >=10
ca125_exp_filtered = ca125_exp[keep,]
```
* Defining the groups 
```{r}
colnames(ca125_exp)
samples <- data.frame(lapply(colnames(ca125_exp)[3:22],
 FUN=function(x){unlist(strsplit(x, split = "\\."))[c(2,3)]}))
colnames(samples) <- colnames(ca125_exp)[3:22]
rownames(samples) <- c("patients","cell_type")
samples <- data.frame(t(samples))
```
* Use DGEList object (edgeR)
```{r}
filtered_data_matrix <- as.matrix(ca125_exp_filtered[,3:22])
rownames(filtered_data_matrix) <- ca125_exp_filtered$ensembl75_id
d = DGEList(counts=filtered_data_matrix, group=samples$cell_type)
```
===Normalization===
* Calculate Normalization factors 
```{r}
d = calcNormFactors(d)
d$samples[1:5,]
# normalization data 
normalized_counts <- cpm(d)
# MDS plot 
plotMDS(d, labels=rownames(samples),
 col = c("darkgreen","blue")[factor(samples$cell_type)])
# Could also do BCV(Biological coeffient of variation) graphing to measure dispersion 
```
===Identifier Mapping=== 
* Tools for mapping: 
** Ensembl Biomart 
** BridgeDB
```{r}
# example using biomaRt
library(biomaRt) 
listEnsemblArcives()[1:10,]
# connect to desired mart
ensembl <- useMart("ensembl")
datasets <- listDatasets(ensembl)
kable(head(datasets),format = "html")
ensembl = useDataset("hsapiens_gene_ensembl",mart=ensembl)
```
==Conclusion==
* Reviewed and implemented code for Data exploration and normalization. 
* Learned identifier mapping and packages used for the procedure. 
* Next: Differential Gene expression, Assignment 2

==Reference==
Ruth Isserlin, Course Lectures (2022)

