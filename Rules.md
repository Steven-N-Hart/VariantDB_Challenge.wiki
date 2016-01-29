In order to participate we do encourage some level of standardization to make this process a bit smoother for everyone.

## *Data*

To make sure the comparisons are as fair as possible, all comparisons need to use the same dataset.  However, the way in which it was used can be in whatever structure you find works best.  In this challenge, we will be using a publicly available dataset: the [1000 Genomes VCF](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20110521/ALL.wgs.phase1_release_v3.20101123.snps_indels_sv.sites.vcf.gz).  This VCF file can be parsed and transformed into any format necessary for your database schema.  *Special Note*: the AD field will need to be parsed in one of the challenges, so make sure you any attention to that!

## *Directory structure*
- Database Name
  - user/
   - README.md
     - This markdown document should explain how to run you code.  Importantly, it must contain sufficient detail so that someone else can replicate your results.  
   - scripts/
     - All scripts used from the initial `curl`/`wget` calls to database import and query will go here.
   - METRICS.md
    - This document should contain the following final results:
     - CODE_CHAR=[integer] #How many characters were used in your database query


## *Transparency*

*All code must be made publicly available*.  In particular, we will make the code available on this site so others can learn from your approach.  No code, no contribution.  Remember, this is a learning exercise and being open is a critical component.

## *Completeness*

All challenges must be addressed.  It would be very simple to devise a solution that works for this particular use case.  That's not what this challenge is designed to address.  Instead, the goal is to identify an appropriate, scalable, and financially feasible to the genomics Big Data problem.
