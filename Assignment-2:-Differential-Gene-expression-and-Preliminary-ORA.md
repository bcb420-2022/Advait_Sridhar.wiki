## Objective

Take the normalized expression data from Assignment #1 and rank genes according to differential expression. Perform thresholded over-representation analysis to highlight dominant themes in the top set of genes.

Estimated time: 6 hours

Actual time: 

Date started: March 15, 2022

Date completed: 

## Procedure

1. set working directory and install required packages
2. import data from assignment 1
3. create heatmap matrix
4. create heatmap

## Results

## Conclusion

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