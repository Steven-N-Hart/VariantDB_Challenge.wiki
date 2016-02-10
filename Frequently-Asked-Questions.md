
##1. What are the motives for this challenge?
 - The motive is to identify a scalable, robust framework for storing, querying and analyzing genomics data.

##2. What size box will you be doing testing on?
 - The test machine is a standard G3 Azure instance. It has the following specs:
   - 8 cores (Intel Xeon E5 v3)
    - 112 GB RAM
    - 1.5 TB disk

##3. Why do you keep saying Big Data when all these test files are small?
 - The goal is to have your work out the conditions on a small test set, and then we will run them on much larger datasets.

##4. Where can I find some Big Data on the web to do more robust testing?
 - Bigger VCF files are common.  [Here](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20130502/) is where you can get the 1000 Genomes data.
 - As for gVCFs, I have no idea.  If someone can point me in the right direction, I will add a link.