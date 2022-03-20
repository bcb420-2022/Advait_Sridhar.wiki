## Objective

Take the normalized expression data from Assignment #1 and rank genes according to differential expression. Perform thresholded over-representation analysis to highlight dominant themes in the top set of genes.

Estimated time: 6 hours

Actual time: 12 hours

Date started: March 15, 2022

Date completed: March 18, 2022

## Procedure

1. Began by installing required packages and loading them

2. Read txt file containing normalized cleaned gene count data 

`atm_count_data <- read.table(file=file.path(getwd(), "A2_data", 
                              "atm_exp_filtered_norm_clean.txt"),
                                    header = TRUE,sep = "\t",
                                    stringsAsFactors = FALSE,
                                    check.names=FALSE)`
2. Created "samples" dataframe including groups and treatments for each sample similar to one in A1 except sample names contained the cell line and treatment name

`samples$sample_name <- paste(as.numeric(gsub("Wouter", "", rownames(samples))), samples$cell_line, samples$treatment, sep = "_")`

3. Created expression matrix and minimal set of count data 

`expression_matrix <- as.matrix(atm_count_data[,3:34])`
`minimal_set <- ExpressionSet(assayData = expression_matrix)`

4. Designed initial model 

`atm_model_design <- model.matrix(~ samples$treatment )`

5. Created linear model using model design and minimal set

`atm_fit <- lmFit(minimal_set, atm_model_design)` 

`atm_fit2 <- eBayes(atm_fit,trend=TRUE)`

6. Computed essential statistics about the expression data

`atm_topfit <- topTable(atm_fit2, coef=ncol(atm_model_design), adjust.method = "none", number = nrow(expression_matrix))`

7. Found number of significantly expressed genes

`length(which(atm_output_hits$P.Value < 0.05))`

8. Repeated steps 4-7 using model matrix that included samples and treatments 

`atm_model_design_corrected <- model.matrix( ~ samples$cell_line + samples$treatment)`

9. Created plot with p values of both models on each axis and shading the regions in which p-values < 0.05 overlap for both models, similar to what is seen in lecture 7. Used this data to generate list of genes of interest.

`plot(two_models_pvalues$atm_pvalue,
     two_models_pvalues$atm_pvalue_corrected,
     col = two_models_pvalues$colour,
     xlab = "Simple model p-values",
     ylab ="Corrected model p-values", 
     main="Simple vs Corrected Model p-values")`

`atm_top_hits <- two_models_pvalues$ensembl_id[two_models_pvalues$colour == "red"]`

10. Created a volcano plot with genes of interest in previous plot highlighted in red.

`two_models_volcano$colour[two_models_volcano$ensembl_id %in% atm_top_hits] <- "red"`

`plot(two_models_volcano$atm_model_logFC,
     two_models_volcano$atm_model_nlog_pvalues,
     col = two_models_volcano$colour,
     xlab = "logFC",
     ylab ="-log10(p-value)",
     xlim = c(-50,50),
     main="logFC vs -log10(p-value) Genes")` 

11. Created heatmap matrix and subsequent heatmap, scaling for genes which were present in the genes of interest list

`atm_heatmap_matrix_tophits <- t(scale(t(atm_heatmap_matrix_scaled[which((two_models_pvalues$ensembl_id) %in% atm_top_hits),])))`

`atm_heatmap <- Heatmap(as.matrix(atm_heatmap_matrix_tophits),
                           cluster_rows = TRUE,
                           cluster_columns = FALSE,
                               show_row_dend = TRUE,
                               show_column_dend = FALSE, 
                               col=atm_heatmap_col,
                               show_column_names = TRUE, 
                               show_row_names = FALSE,
                               show_heatmap_legend = TRUE,
                               column_names_gp = gpar(fontsize = 6),
                               heatmap_legend_param = list(title = "Expression"),
                               name = "Heatmap"
                               )`

12. Created lists of ranked genes, upregulated genes, and downregulated genes based on heatmap

`atm_ranked_genes <- data.frame(genename = atm_top_hits_corrected$hgnc_symbol, F_stat = atm_top_hits_corrected$rank)`

`atm_upregulated_genes <- atm_top_hits_corrected$hgnc_symbol[which(atm_top_hits_corrected$logFC > 0)]`

`atm_downregulated_genes <- atm_top_hits_corrected$hgnc_symbol[which(atm_top_hits_corrected$logFC < 0)]`

13. Performed gene list enrichment analysis using gprofiler2 package, generating table and plots by querying with annotation databases.

`atm_gost <- gost(query = atm_top_hits, organism = "hsapiens")`

`atm_gost$result$query <- "Top Hits from Query of Genes of Interest"
head(atm_gost$result)`

`gostplot(atm_gost, capped = FALSE, interactive = FALSE)`

## Results

Differential gene expression analysis was successfully performed with a final heatmap that displayed differential expression across all samples in the experiment. The genes that were analyzed included those that were significantly expressed in two different models that took into account the treatments, cell lines, and expression data of all samples. This set of genes and its relevant logFC and -log(pvalues) were used to create a volcano plot and create lists of genes that were either upregulated or downregulated. These 2 sets of genes was used for further enrichment analysis.

Gene list enrichment analysis was successfully performed using g:profiler. For each query, one gene list was returned with terms from 11 databases. The GLEA performed for the entire list of top hits generated a plot that was the upregulated and downregulated genes put together. Plotting the upregulated and downregulated sets of genes separately simply parsed the whole set of genes into one that had positive logFC values and one that had negative logFC values. They all maintained the same background of all annotated genes. Most of the results were in the GO:BP annotation database for both sets of genes and TF for upregulated genes. 

## Conclusion

Normalized expression counts from A1 was used to analyze differential expression across samples, and create lists of significantly upregulated and downregulated genes. These lists of genes were profiles using annotation databases and the function of upregulated and downregulated genes were discerned. Interpretations were drawn from this analysis using the researchers conclusions as well as outside material on top queries that showed up as a result of the enrichment analysis. Further analysis on these factors will be performed in the next assignment.

## Outlook

This assignment was my first exposure to creating heatmaps and calculating differential expression of a set of genes based on an experiment. Although challenging and required me to study a lot of functions outside the scope of the course, it was a good way to gain insight into the results of the researchers experiment and see if my independent analysis was able to match up to theirs. Some things I need to work on are gaining an even better understanding of the biological basis of their experiment so that I understand the real significance of the results of the enrichment analysis. 

## References

Gu Z, Gu L, Eils R, Schlesner M, Brors B (2014). “circlize implements and enhances circular visualization in R.” Bioinformatics, 30, 2811-2812.

Gu Z, Eils R, Schlesner M (2016). “Complex heatmaps reveal patterns and correlations in multidimensional genomic data.” Bioinformatics.

Huber W, Carey VJ, Gentleman R, Anders S, Carlson M, Carvalho BS, Bravo HC, Davis S, Gatto L, Girke T, Gottardo R, Hahne F, Hansen KD, Irizarry RA, Lawrence M, Love MI, MacDonald J, Obenchain V, Ole’s AK, Pag’es H, Reyes A, Shannon P, Smyth GK, Tenenbaum D, Waldron L, Morgan M (2015). “Orchestrating high-throughput genomic analysis with Bioconductor.” Nature Methods, 12(2), 115–121. http://www.nature.com/nmeth/journal/v12/n2/full/nmeth.3252.html.

Huiting, W., Dekker, S. L., Joris C. J. van der Lienden, Mergener, R., Furtado, G. V., Gerrits, E., Musskopf, M. K., Oghbaie, M., Stefano, L. H. D., Waarde-Verhagen, M. A. W. H. van, Couzijn, S., Barazzuol, L., LaCava, J., Kampinga, H. H., & Bergink, S. (2021, January 1). Targeting DNA topoisomerases or checkpoint kinases results in an overload of chaperone systems, triggering aggregation of a metastable subproteome. bioRxiv. Retrieved February 18, 2022, from https://www.biorxiv.org/content/10.1101/2021.06.04.447142v1

Isserlin, R. (2022). Differential Expression. Retrieved March 18, 2022, from https://q.utoronto.ca/courses/248455/files/19309003?module_item_id=3480535

Isserlin, R. (2022). Annotation Dataset and Intro to Pathway analysis. Retrieved March 18, 2022, from https://q.utoronto.ca/courses/248455/files/19306012?module_item_id=3480061

Kolberg L, Raudvere U, Kuzmin I, Vilo J, Peterson H (2020). “gprofiler2– an R package for gene list functional enrichment analysis and namespace conversion toolset g:Profiler.” F1000Research, 9 (ELIXIR)(709). R package version 0.2.1.

Li, M., & Liu, Y. (2016). Topoisomerase I in Human Disease Pathogenesis and Treatments. Genomics, proteomics & bioinformatics, 14(3), 166–171. https://doi.org/10.1016/j.gpb.2016.02.004

Mitrea, D.M., Cika, J.A., Stanley, C.B. et al. (2018). Self-interaction of NPM1 modulates multiple mechanisms of liquid–liquid phase separation. Nat Commun 9, 842. https://doi.org/10.1038/s41467-018-03255-3

Morgan, M. (2021). BiocManager: Access the Bioconductor Project Package Repository. R package version 1.30.16. https://CRAN.R-project.org/package=BiocManager

Ritchie ME, Phipson B, Wu D, Hu Y, Law CW, Shi W, Smyth GK (2015). “limma powers differential expression analyses for RNA-sequencing and microarray studies.” Nucleic Acids Research, 43(7), e47. doi: 10.1093/nar/gkv007.

Xie Y (2021). knitr: A General-Purpose Package for Dynamic Report Generation in R. R package version 1.37, https://yihui.org/knitr/.
