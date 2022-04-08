## Objective

Use the ranked list of genes produced after differential gene expression analysis to perform a non-thresholded GSEA and visualize the results in Enrichment Map in Cytoscape. Use Bader lab genesets to apply a post-analysis of transcription factors related to nodes in the Enrichment Map.

Estimated time: 4 hours

Actual time: 6 hours

Date started: April 1, 2022

Date completed: April 7, 2022

## Procedure

1. Install and load packages required to show ranked gene list and download Bader lab genesets. 

2. Downloading Bader lab pathways file (Isserlin, 2022)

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

3. Download GSEA from [Broad Institute](http://www.gsea-msigdb.org/gsea/downloads.jsp) (Subramanian et al, 2005)

4. Load Bader lab GMT file and ranked list txt file into pre-ranked GSEA with 1000 permutations, No_Collapse for gene symbols, max genesets at 200 and minimum at 15

5. View html output of upregulated and downregulated genes to find key characteristics

6. Download [Cytoscape](https://cytoscape.org/download.html) (Shannon et al, 2003)

7. Download [EnrichmentMap](https://apps.cytoscape.org/apps/enrichmentmap) App for Cytoscape (Reimand et al, 2019)

8. Create a new Enrichment Map with tsv files for positive and negative enrichment results from the GSEA as the parameters for 'Enrichments Pos' and 'Enrichments Neg', latest Bader lab human symbol [genesets](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt) as the GMT file (Merico et al, 2010), and the ranked list of genes for the Ranks parameter, with default q- and p-value cutoffs that have no threshold. 

9. Use 'Analyze network' in Tools to find number of nodes, edges, and other significant characteristics of the resulting network

10. Use AutoAnnotate tool (Kucera et al, 2016) with default parameters and column labels set to 'GS_DESCR'. Reorganize clusters to make annotations legible.

11. Downloaded Transcription Factors (Merico et al, 2010) [dataset](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/TranscriptionFactors/Human_TranscriptionFactors_MSigdb_April_01_2022_symbol.gmt) from Bader Lab

12. Add transcription factors as a signature gene set and perform a Mann-Whitney two-sided set with threshold at 0 for ease of visualization

13. Perform research and explain findings 

## Results

A non-thresholded Gene Set Enrichment Analysis was successfully performed using the GSEA program from the Broad Institute (Subramanian et al, 2005). The results showed a list of most relevant genesets from the Bader lab GMT file (Merico et al, 2010) that were upregulated or downregulated according to the original ranked gene list. These results were used to create a network in Enrichment Map (Reimand et al, 2019) that cause these genesets to cluster based on how similar they were to one another. These clusters were annotated using AutoAnnotate (Kucera et al, 2016) and the geneset description as the name of each cluster. The most significant clusters were mapped to relevant transcription factors in post-analysis. The results were interpreted and analyzed according to relevant literature.

## Conclusion

The results from the GSEA showed that the upregulated genes of the positive phenotype mostly related to ribosomal proteins and protein translation processes. The downregulated genes had functions to do with signaling and development. Viewing the annotated clusters in Cytoscape (Shannon et al, 2003) showed similar outcomes, with the main clusters that were upregulated having 'translation' or 'transcript' in their name and the downregulated clusters having 'signaling' in their annotations. This is in line with the researchers' predictions as they found that knocking out the ATM kinase in cell lines can cause protein aggregation because there is no cell cycle arrest or response to DNA damage that is normally associated with this kinase molecule (Huiting et al, 2021). The post analysis transcription factors associated with the most significant cluster, 'decay complex translation', had functions that were involved in transcription initiation, mRNA splicing, and hormonal signaling, which were all upregulated and would likely lead to protein aggregation (Spritz et al, 1987) (Dong et al, 2020) (Frontini et al, 2005). The downregulation of signaling wasn't explained by the researchers, but further research suggests ATM kinase may be involved in signal transduction and the excessive protein aggregation may disturb tissue development, which suggests why these pathways were downregulated (Stracker et al, 2013). This research is consequential as it has direct implications in cancer phenotypes and neurodegeneration, which are issues that are increasing in their prevalence around the world.

## Outlook

This assignment exposed me to network analysis for the first time, and it was a valuable experience playing around with Enrichment Map in Cytoscape. Some strengths of my analysis show how it closely resembled the researchers' findings as well as adding a new focus on why some pathways were downregulated. Something I could improve upon is learning how to conduct this analysis through R and making sure that all parameters are fully understood and tweaked accordingly rather than settling with default settings in most cases. I think it is extremely useful to perform this kind of analysis in order to get a systems outlook on biological processes and understand them holistically rather than by each individual process.

## References

Barrett T, Wilhite SE, Ledoux P, Evangelista C, Kim IF, Tomashevsky M, Marshall KA, Phillippy KH, Sherman PM, Holko M, Yefanov A, Lee H, Zhang N, Robertson CL, Serova N, Davis S, Soboleva A.(2013).
NCBI GEO: archive for functional genomics data sets--update.
Nucleic Acids Res. 41(Database issue):D991-5.

Dong, G., Ma, G., Wu, R., Liu, J., Liu, M., Gao, A., Li, X., A, J., Liu, X., Zhang, Z., Zhang, B., Fu, L., &amp; Dong, J.-T. (2020). ZFHX3 promotes the proliferation and tumor growth of ER-positive breast cancer cells likely by enhancing stem-like features and MYC and TBX3 transcription. Cancers, 12(11), 3415. https://doi.org/10.3390/cancers12113415 

EMBL-EBI. (2013). Gene ontology and go annotations. QuickGO. Retrieved April 7, 2022, from https://www.ebi.ac.uk/QuickGO/term/GO:0000462 

Frontini, M., Soutoglou, E., Argentini, M., Bole-Feysot, C., Jost, B., Scheer, E., &amp; Tora Làszlò. (2005). TAF9b (formerly TAF9L) is a bona fide taf that has unique and overlapping roles with TAF9. Molecular and Cellular Biology, 25(11), 4638–4649. https://doi.org/10.1128/mcb.25.11.4638-4649.2005 

Huiting, W., Dekker, S. L., Joris C. J. van der Lienden, Mergener, R., Furtado, G. V., Gerrits, E., Musskopf, M. K., Oghbaie, M., Stefano, L. H. D., Waarde-Verhagen, M. A. W. H. van, Couzijn, S., Barazzuol, L., LaCava, J., Kampinga, H. H., & Bergink, S. (2021, January 1). Targeting DNA topoisomerases or checkpoint kinases results in an overload of chaperone systems, triggering aggregation of a metastable subproteome. bioRxiv. Retrieved February 18, 2022, from https://www.biorxiv.org/content/10.1101/2021.06.04.447142v1

Isserlin, R. (2022). Recap and GSEA. Retrieved April 7, 2022, from https://q.utoronto.ca/courses/248455/files/19913542?module_item_id=3542022&fd_cookie_set=1

Isserlin, R. (2022). Cytoscape101. Retrieved April 7, 2022, from https://q.utoronto.ca/courses/248455/files/18120903?module_item_id=3210910

Isserlin, R. (2022). Enrichment Map and other Cytoscape Apps. Retrieved April 7, 2022, from https://q.utoronto.ca/courses/248455/files/18120900?module_item_id=3210911

Isserlin, R. (2022). Post Analysis. Retrieved April 7, 2022, from https://q.utoronto.ca/courses/248455/files/20207314?module_item_id=3574594

Kucera, M., Isserlin, R., Arkhangorodsky, A., &amp; Bader, G. D. (2016). AutoAnnotate: A Cytoscape app for summarizing networks with Semantic Annotations. F1000Research, 5, 1717. https://doi.org/10.12688/f1000research.9090.1 

Merico, D., Isserlin, R., Stueker, O., Emili, A., &amp; Bader, G. D. (2010). Enrichment map: A network-based method for gene-set enrichment visualization and interpretation. PLoS ONE, 5(11). https://doi.org/10.1371/journal.pone.0013984 

Nakaya, T. (2022). A specific gene-splicing alteration in the SNRNP70 gene as a hallmark of an ALS subtype. Gene, 818, 146203. https://doi.org/10.1016/j.gene.2022.146203 

Reimand, J., Isserlin, R., Voisin, V., Kucera, M., Tannus-Lopes, C., Rostamianfar, A., Wadi, L., Meyer, M., Wong, J., Xu, C., Merico, D., &amp; Bader, G. D. (2019). Pathway enrichment analysis and visualization of OMICS data using G:Profiler, GSEA, Cytoscape and EnrichmentMap. Nature Protocols, 14(2), 482–517. https://doi.org/10.1038/s41596-018-0103-9 

Shannon, P., Markiel, A., Ozier, O., Baliga, N. S., Wang, J. T., Ramage, D., Amin, N., Schwikowski, B., &amp; Ideker, T. (2003). Cytoscape: A software environment for integrated models of Biomolecular Interaction Networks. Genome Research, 13(11), 2498–2504. https://doi.org/10.1101/gr.1239303 

Spritz, R. A., Strunk, K., Surowy, C. S., Hoch, S. O., Barton, D. E., &amp; Francke, U. (1987). The human U1-70K snrnp protein: Cdna cloning, chromosomal localization, expression, alternative splicing and RNA-binding. Nucleic Acids Research, 15(24), 10373–10391. https://doi.org/10.1093/nar/15.24.10373 

Stracker, T. H., Roig, I., Knobel, P. A., &amp; Marjanović, M. (2013). The ATM signaling network in development and disease. Frontiers in Genetics, 4. https://doi.org/10.3389/fgene.2013.00037 

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102

Venkataraman, K., Guja, K. E., Garcia-Diaz, M., &amp; Karzai, A. W. (2014). Non-stop mrna decay: A special attribute of trans-translation mediated ribosome rescue. Frontiers in Microbiology, 5. https://doi.org/10.3389/fmicb.2014.00093

Xie Y (2021). knitr: A General-Purpose Package for Dynamic Report Generation in R. R package version 1.37, https://yihui.org/knitr/.
