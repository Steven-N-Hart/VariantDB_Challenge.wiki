

In order to participate we do encourage some level of standardization to make this process a bit smoother for everyone.

## *Data*

To make sure the comparisons are as fair as possible, all comparisons need to use the same dataset.  However, the way in which it was used can be in whatever structure you find works best.  In this challenge, we will be using a publicly available dataset: the [1000 Genomes](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20130502/).  These files can be parsed and transformed into any format necessary for your database schema.  All data must be loaded into your database, so no pre-filtering!

***Special Note***: the AD field in the VCF file will need to be parsed in one of the challenges, so make sure you pay attention to that!  See more details about each challenge on the [Home page](https://github.com/Steven-N-Hart/VariantDB_Challenge/wiki).

## *Directory structure*
- **_Database Name_**
  - **_user/_**
    - _README.md_
      - This markdown document should explain how to run you code.  Importantly, it must contain sufficient detail so that someone else can replicate your results.  This would include which particular database version you use, any instructions for sharding  or indexing, etc.  
    - _SCHEMAs.md_
      - This document should contain an example entry for each document or table in your database, so that users can easily understand your design at a glance.
    - _**scripts/**_
      - All scripts used from the initial `curl` or `wget` calls to database import and query will go here.  This is important because all challenges will be replicated on an identical piece of hardware to they can be systematically compared.  This is how we ensure results aren't better just because someone had a bigger, faster computer. **Note: :whale: [Docker](https://www.docker.com/) containers are extremely helpful here!**

## *Transparency*

*All code must be made publicly available*.  In particular, we will make the code available on this site so others can learn from your approach.  No code, no contribution.  Remember, this is a learning exercise and being open is a critical component.

## *Completeness*

All challenges must be addressed.  It would be very simple to devise a solution that works for a particular use case.  That's not what this challenge is designed to address.  Instead, the goal is to identify an appropriate, scalable, and financially feasible solution to the genomics Big Data problem.


# [Let's Get Started](https://github.com/Steven-N-Hart/VariantDB_Challenge/wiki).