## Objective

Analyze gene list on Github using G:Profiler and answer relevant questions

Estimated time: 1 hour

Actual time: 2 hours

Date started: Tuesday, March 8, 2022

Date completed: Tuesday, March 8, 2022

## Procedure

1. Use list of genes to run a query on G:Profiler
2. Select Reactome, Go biological process, and Wiki pathways as data sources
3. Select Benjamini-Hochberg FDR under multiple hypothesis testing
4. Answer questions given on Quercus

## Results

1. What is the top term returned in each data source?

GO:BP -> "immune system process"

REAC -> "Immune System"

WP -> "TYROBP causal network in microglia"

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO:BP "immune system process" T -> 2748

REAC "Immune System" T -> 2041

WP "TYROBP causal network in microglia" T -> 63

3. How many genes from our query are found in the above genesets?

GO:BP "immune system process" T∩Q -> 287

REAC "Immune System" T∩Q -> 218

WP "TYROBP causal network in microglia" T∩Q -> 27

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

The results changed for GO:BP and REAC but not for WP. For GO:BP, the top result is "antigen processing and presentation" with 127 genes returned and 43 in common with the query. For REAC, the top result is "immunoregulatory interactions between a lymphoid and a non lymphoid cell" with 181 genes returned and 46 in common with the query. 

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

I think this list represents the immunoreactive subtype of ovarian cancer due to the high presence of pathways related to T cell activation and other immune responses. (The Cancer Genome Atlas Research Network, 2011).

Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

TFEC is not found in any of the pathways returned by g:profiler for our query.

## References

The Cancer Genome Atlas Research Network. Integrated genomic analyses of ovarian carcinoma. Nature 474, 609–615 (2011). https://doi.org/10.1038/nature10166

Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369
