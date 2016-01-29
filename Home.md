#Welcome to the VariantDB_Challenge wiki!

Thank you for your interest in this project! This is how we think this project will work.

## Challenge #1. The multiple source integration problem
The crux of this problem is that multiple pieces of metadata are often required to interpret the genomic data.  In database-speak, this is the equivalent of using `JOINS` on multiple data sets.  Using `JOINS` is a critical element, since it it unfeasible to replicate all the data into the same collection/table due to the large sizes and amounts of data that is required.  This challenge is to figure out the most efficient query structure and data storage architecture to address the computationally expensive `JOIN` problem in the context of biological discovery.

1.  Download the [1000 Genomes VCF](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20110521/ALL.wgs.phase1_release_v3.20101123.snps_indels_sv.sites.vcf.gz).  
2.  Download the [PED file]( ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20110521/README.sample_cryptic_relations) that lists samples with cryptic relatedness.
3.  Download the [population description file](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20110521/phase1_integrated_calls.20101123.ALL.panel)
  - Note: the populations we are looking for on the later query are in column 3, e.g. CEU, AFR, ASN, etc.
4.  Transform the VCF and *tsv files into formats that can be loaded into your database.
5.  Import files into database
6.  Perform the following query:
  - for samples that are not in the cryptic relatedness file - except for the ASW samples that are not siblings
  - find all the heterozygous variants (GT=0/1) where
  - the alternate allele depth (the 2nd number in AD field) > 30 and 
  - the genotype quality (GQ) is > than 30
  - count the number of variants that occur in each population
7.  Once you decide on what your best query/db structure, submit a pull request and we'll post your results.


