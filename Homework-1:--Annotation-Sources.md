## Objective

Find an annotation data set for human genes

Estimated time: 1 hour 30 minutes

Actual time: 2 hours

Date started: Sunday, February 27, 2022

Date completed: Sunday, February 27, 2022

## Procedure

1. Google annotation data sets for human genes
2. Find one that is interesting and suitable
3. Play around with the website and find out how to use it
3. Answer the questions in the HW assignment on Quercus
4. Post data set on course wiki

## Results

Annotated human gene data set I found is called [gnomAD](https://gnomad.broadinstitute.org/).

 1. What sort of data is it? What sort of information does it offer us?

gnomAD contains harmonized whole genome and whole exome data. It's a compendium of human genetic information from numerous human genome sequencing projects, and contains data of variation in human genomes from various locations around the world. 

 2. When and where was it published? Was it published?

It was originally published in [2017](https://macarthurlab.org/2017/02/27/the-genome-aggregation-database-gnomad/) by the Broad Institute in Cambridge, Massachusetts. The flagship paper for the latest version of gnomAD was published in 2020, and can be found [here](https://www.nature.com/articles/s41586-020-2308-7).

 3. Is this annotation set updated regularly or is it a static source?

It is updated regularly, with various updates added monthly. The [changelog](https://gnomad.broadinstitute.org/news/changelog/) can be found here.

 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

The browser can be found [here](https://gnomad.broadinstitute.org/). Download information can be found [here](https://gnomad.broadinstitute.org/downloads). 

 5. How is the data formatted and released? Does it exist in some sort of standard file format?

The data can be downloaded through the browser in CSV format, but whole genomes or datasets are downloaded through Google Cloud, AWS, or Azure. These take on the file format .vcf.bgz which is standard for whole genomes, exomes, and mtDNA.    

 6. What identifiers are associated with these annotations?

Ensembl gene ids are used to detail the entry, while rsID annotations are used for SNPs to describe mutations. They also use GENECODE (also developed by Broad Institute) to identify gene names and variants.

## Conclusion

The gnomAD browser is a useful tool to find genetic variation in various genes between human populations across the world. The dataset contains whole genome and whole exome data of various populations, as well as SNP identifiers. Data can be downloaded through the site itself, or using Google Cloud, AWS, or Azure commands. 

## References

Karczewski, K.J., Francioli, L.C., Tiao, G. et al. The mutational constraint spectrum quantified from variation in 141,456 humans. Nature 581, 434–443 (2020). https://doi.org/10.1038/s41586-020-2308-7/ 

Karczewski, K. et. al. (2020, March 17). The Genome Aggregation Database (gnomad). MacArthur Lab. Retrieved February 27, 2022, from https://macarthurlab.org/2017/02/27/the-genome-aggregation-database-gnomad/ 
