## Objective

Use the ranked list of genes produced after differential gene expression analysis to perform a non-thresholded GSEA and visualize the results in Enrichment Map in Cytoscape. Use Bader lab genesets to apply a post-analysis of transcription factors related to nodes in the Enrichment Map.

Estimated time: 4 hours

Actual time: 6 hours

Date started: April 1, 2022

Date completed: April 7, 2022

## Procedure

1. Install and load packages required to show ranked gene list and download Bader lab genesets. 

2. Downloading Bader lab pathways file 

`bader_url = "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"`
`filename = getURL(bader_url)`
`tc = textConnection(filename)`
`contents = readLines(tc)`
`close(tc)`

#Searching for file that only includes pathways
`rx = gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_no_GO_iea.*.)(.gmt)(?=\">)", contents,
    perl = TRUE)`
`bader_file = unlist(regmatches(contents, rx))`
`dest_file <- file.path("A3_data", bader_file)`

#Downloading file to working directory
`download.file(paste(bader_url, bader_file, sep = ""), destfile = dest_file)`

3. Download GSEA from [Broad Institute](http://www.gsea-msigdb.org/gsea/downloads.jsp)

4. Load Bader lab GMT file and ranked list txt file into pre-ranked GSEA with 1000 permutations, No_Collapse for gene symbols, max genesets at 200 and minimum at 15

5. View html output of upregulated and downregulated genes to find key characteristics

6. Download [Cytoscape](https://cytoscape.org/download.html)

7. Download [EnrichmentMap](https://apps.cytoscape.org/apps/enrichmentmap) App for Cytoscape 

8. Create a new Enrichment Map with tsv files for positive and negative enrichment results from the GSEA as the parameters for 'Enrichments Pos' and 'Enrichments Neg', latest Bader lab human symbol [genesets](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt) as the GMT file, and the ranked list of genes for the Ranks parameter, with default q- and p-value cutoffs that have no threshold. 

9. Use 'Analyze network' in Tools to find number of nodes, edges, and other significant characteristics of the resulting network

10. Use AutoAnnotate tool with default parameters and column labels set to 'GS_DESCR'. Reorganize clusters to make annotations legible.

11. Downloaded Transcription Factors [dataset](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/TranscriptionFactors/Human_TranscriptionFactors_MSigdb_April_01_2022_symbol.gmt) from Bader Lab

12. Add transcription factors as a signature gene set and perform a Mann-Whitney two-sided set with threshold at 0 for ease of visualization

13. Perform research and explain findings 


## Results

A non-thresholded Gene Set Enrichment Analysis was successfully performed using the GSEA program from the Broad Institute. The results showed a list of most relevant genesets according to the original ranked gene list and 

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
