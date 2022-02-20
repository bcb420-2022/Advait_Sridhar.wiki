## Objective

To clean and assess the dataset of interest, map ensembl gene identifiers to HUGO symbols, normalize expression values, and interpret results.

Estimated time: 6 hours

Actual time: 12 hours

Date started: February 11, 2022

Date completed: February 17, 2022

## Procedure

1. Began by installing required packages and loading them

2. Downloaded data using 

`getGEOSuppFiles('GSE')`

3. Read data to atm_exp variable using 

`atm_exp <- read.delim(gene_names[1], header=TRUE, check.names = FALSE)`

2. Looked at columns and rows using 

`dim(atm_exp)`

3. Created "samples" dataframe including groups and treatments for each sample

4. Mapped ensemble ids to HUGO gene symbols using biomaRt package, specifically 

`genes <- atm_exp$ensembl_id`

`gene_list <- getBM(filters = "ensembl_gene_id", attributes = c("ensembl_gene_id", "hgnc_symbol"), values = genes, mart = ensembl)`

4. Cleaned data by omitting irrelevant rows and sorting by counts

`atm_exp <- atm_exp[-c(60200:60204), ]`

`atm_gene_counts <- sort(table(atm_exp$ensembl_id), decreasing = TRUE)`

5. Converted row counts to counts per million for ease of analysis using

`cpms <- cpm(atm_exp[,3:34])`

6. Filtered data by only including counts above 10 per row

`keep <- rowSums(cpms >1) >=10`

`atm_exp_filtered <- atm_exp[keep,]`

7. Graphed a boxplot using the log2 of the cpm for columns containing expression values and hiding outliers. 

`atm_boxplot <- log2(cpm(atm_exp_filtered[,3:34]))`

`boxplot(atm_boxplot, xlab = "Samples", ylab = "log2 CPM", 
        las = 2, cex = 0.5, cex.lab = 1,
        cex.axis = 0.5, main = "ATM RNASeq Samples", outline = FALSE)`

8. Created a density plot and plotted after iterating through data with a for loop

`atm_counts_density <- apply(log2(cpm(atm_exp_filtered[,3:34])), 2, density)`

9. Created a container using DGEList from edgeR package and converted to cpm after calculating normalization factors

10. Created an MDS plot to visualize sample separation

`plotMDS(d, labels=rownames(samples),
  col = c("red", "blue", "green", "black")[factor(samples$treatment)])`

11. Created a matrix using sample data used it to calculate dispersion, visualized in a BCV plot

`model_design <- model.matrix(~samples$cell_line + samples$treatment+0)`

`d <- estimateDisp(d, model_design)`

`plotBCV(d)`

12. Further analyzed mean-var relationship through mean-var plot

`plotMeanVar(d, show.raw.vars = TRUE, show.tagwise.vars=TRUE, NBline=TRUE, 
            show.ave.raw.vars = TRUE,show.binned.common.disp.vars = TRUE)`

13. Made rownames of original filtered dataframe the HUGO gene symbols and wrote out final, formatted table into csv

`rownames(atm_exp_filtered) <- make.names(atm_exp_filtered$hgnc_symbol, unique = TRUE)`

`write.csv(atm_exp_filtered,"atm_exp_filtered.csv", row.names = TRUE)`

## Results

The final result was a filtered, cleaned, and normalized dataset displaying HUGO gene symbols and their relative counts in each sample. This was arrived at through the use of numerous packages included in base R and Bioconductor, along with multiple plots and graphs to assess the quality of the data at hand. The final notebook can be found [here](https://github.com/bcb420-2022/Advait_Sridhar/blob/main/Assignment_1_Advait.Rmd).

## Conclusion

I used Bioconductor in R to analyze expression data in an experiment listed on GEO datasets. After downloading the data, I cleaned, assessed, and normalized its values to arrive at a dataframe suitable for further analysis. The final product of this assignment was a dataframe where ensembl ids were mapped to individual HUGO gene symbols, which were listed as row names for expression values in each sample. The steps of analysis were interpreted and documented, and coverage was measured as the proportion of genes in the final dataset that were present in the original dataset.

## Outlook

This was my first time analyzing RNASeq data, and I learnt a lot of methods that can be used to determine how the data is distributed, ways to remove duplicates and outliers, and querying databases to find relevant information like gene symbols. I do not have a lot of experience with this level of statistical computing, so it is important for me to understand the biological and mathematical reasoning behind each plot that is created. Additionally, I should choose my database while keeping in mind the goals of the assignment, as I ran into issues during pre-processing like figuring out sample groups and their treatments (which I had to manually insert after finding them on the GEO website). It is also important to read the original paper and completely understand the experimental design before playing with the data, which I had to do multiple times.

Note: This journal entry was updated on February 18, 2022 to fill missing information. In future entries, I plan to take all notes while performing the tasks instead of writing in hindsight.

Note 2 (February 20, 2022): Added a [citations](https://github.com/bcb420-2022/Advait_Sridhar/blob/main/Assignment_1_Advait_citations.pdf) document to clearly detail sources used for this assignment, as I had only listed them in this journal entry and not on the project document.

## References

Barrett T, Wilhite SE, Ledoux P, Evangelista C, Kim IF, Tomashevsky M, Marshall KA, Phillippy KH, Sherman PM, Holko M, Yefanov A, Lee H, Zhang N, Robertson CL, Serova N, Davis S, Soboleva A. NCBI GEO: archive for functional genomics data sets--update. Nucleic Acids Res. 2013 Jan;41(Database issue):D991-5.

Huiting, W., Dekker, S. L., Joris C. J. van der Lienden, Mergener, R., Furtado, G. V., Gerrits, E., Musskopf, M. K., Oghbaie, M., Stefano, L. H. D., Waarde-Verhagen, M. A. W. H. van, Couzijn, S., Barazzuol, L., LaCava, J., Kampinga, H. H., &amp; Bergink, S. (2021, January 1). Targeting DNA topoisomerases or checkpoint kinases results in an overload of chaperone systems, triggering aggregation of a metastable subproteome. bioRxiv. Retrieved February 18, 2022, from https://www.biorxiv.org/content/10.1101/2021.06.04.447142v1 

Isserlin, R. (2021). Exploring the data and basics of Normalization. Retrieved February 18, 2022, from https://q.utoronto.ca/courses/248455/files/18120878?module_item_id=3210853 

Isserlin, R. (2022). Data exploration and Identifier mapping. Retrieved February 18, 2022, from https://q.utoronto.ca/courses/248455/files/19306012?module_item_id=3480061

Morgan, M. (2021). BiocManager: Access the Bioconductor Project Package Repository. R package version 1.30.16. https://CRAN.R-project.org/package=BiocManager