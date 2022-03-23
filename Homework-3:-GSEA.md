## Objective

Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores), perform a GSEA preranked analysis using the following parameters:

1. mesenchymal vs immuno rank file for ranked file
2. genesets from the baderlab geneset collection from March 1, 2021 containing GO biological process, no IEA and pathways for gene set database
3. maximum geneset size of 200
4. minimum geneset size of 15
5. gene set permutation

Estimated time: 1 hour

Actual time: 2 hours

Date started: Tuesday, March 22, 2022

Date completed: Tuesday, March 22, 2022

## Procedure

1. Download mesenchymal vs immuno rank file from [github](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

2. Download bader lab gene set using code provided in class

`gmt_url = "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"`

`filenames = getURL(gmt_url)`

`tc = textConnection(filenames)`

`contents = readLines(tc)`

`close(tc)`

`rx = gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_no_GO_iea.*.)(.gmt)(?=\">)", contents,
    perl = TRUE)`

`gmt_file = unlist(regmatches(contents, rx))`

`dest_gmt_file <- file.path(getwd(), gmt_file)`

`download.file(paste(gmt_url, gmt_file, sep = ""), destfile = dest_gmt_file)`

3. Download GSEA from [Broad Institute](https://www.gsea-msigdb.org/gsea/downloads.jsp) 

4. Place bader lab file in gene sets database field and mesenchymal vs immuno rank file in the ranked list field

5. Set max size as 200 and min size as 15

6. View results through index.html in the output file

## Results

1. Explain the reasons for using each of the above parameters.

mesenchymal vs immuno ranked file was used to query these genes and their ranks against those in the Bader lab dataset. Bader lab dataset was used as a background containing GO:BP annotations to give relevant terms to the significantly ranked genes in the mesenchymal vs immuno rank file. Max size is 200 for the number of genes that show up for each relevant term, while minimum is 15. The maximum was changed from 1000 to 200 to increase specificity and prevent delays in analysis, while minimum was set at 15 to ensure irrelevant gene sets weren't included.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

Mesenchymal: 

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

Immunoreactive:

HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

a. What is its pvalue, ES, NES and FDR associated with it.

Mesenchymal: 

p value < 0.001

ES = 0.8629147

NES = 2.5686784

FDR < 0.001

Immunoreactive:

p value < 0.001

ES = -0.85799634

NES = -2.9308617

FDR < 0.001

b. How many genes in its leading edge?

Mesenchymal: 81

Immunoreactive: 59

c. What is the top gene associated with this geneset.

Mesenchymal: FBN1

Immunoreactive: GBP4

## References

Isserlin, R. (2022). Recap and GSEA. Retrieved March 22, 2022, from https://q.utoronto.ca/courses/248455/files/19913542?module_item_id=3542022&fd_cookie_set=1

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., &amp; Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102 

