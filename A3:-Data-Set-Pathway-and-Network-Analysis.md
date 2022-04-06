__TOC__

-----
Time estimated: 10 h; taken:  7h; <br>
Date started: 2022-03-15; completed: 2022-03-16
-----

==Objective==
* Differential Gene Expression 
* Thresholded over-representation Analysis 

==Procedure==
* Using the same data chosen in A1, load the data as data frame. 
* Plot MDS to demonstrate the choice of data. 
* install and load necessary packages. 

===Differential Gene Expression ===
* Calculate p-values for each of the genes 
* Calculate number of gene passed the threshold p-value < 0.05 and number of genes that passed correction. 
* Model binomial distribution gene counts using edgeR for differential expression calculation. 
* Plot BCV to estimate dispersion. 
* Calculate differential expression using Quasi liklihood model. (Quasi used for complicated models and for bulk RNASeq experiments.) 
* Used ComplexHeatmap package to visualize differentially expressed genes. 

===Thresholded over-representation Analysis ===
* Used g:profiler to perform tasks. 
* gene lists used were 'allGenes', 'upregulated_genes', 'downregulated_genes'. 

===Interpretation ===
1. Do the over-representation results support conclusions or mechanism discussed in the original paper?

According to the original paper the up-regulated gene with more than 2 fold change found were 1401 while I found 1293 which is not the same but similar.
Result on down-regulated gene was not discussed in the original paper. 
```{r}
head(qlf_output_hits_withgn)
up_gene_symbol <- qlf_output_hits_withgn$Var.1[which(qlf_output_hits$table$PValue < 0.05 & qlf_output_hits$table$logFC > 1)]

length(up_gene_symbol) #1293
```
2. Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your results.
According to the result the upregulated genes are mostly metabolic and cellular processes and the overall analysis can be supported by the original paper : https://pubmed.ncbi.nlm.nih.gov/28967919/


==Result/Conclusion==
* Created RNotebook and successfully conducted differential gene expression by plotting visual representations and thresholded over-representation analysis. 
** [https://github.com/bcb420-2022/Jiyun_Won/blob/main/A2.Rmd  A2.Rmd]
** [https://github.com/bcb420-2022/Jiyun_Won/blob/main/A2.html  A2.html]

<br>

