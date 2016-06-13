
###1. What are the motives for this challenge?
 - The motive is to identify a scalable, robust framework for storing, querying and analyzing genomics data.

###2. What size box will you be doing testing on?
 - The test machine is a standard G3 Azure instance. It has the following specs:
   - 8 cores (Intel Xeon E5 v3)
    - 112 GB RAM
    - 1.5 TB disk

> If your configuration specs aren't suited for this that's ok too.  Just tell us what you want the configuration to be and we will test it


###3. Why do you keep saying Big Data when all these test files are small?
 - The goal is to have your work out the conditions on a small test set, and then we will run them on much larger datasets.

###4. Where can I find some Big Data on the web to do more robust testing?
 - Bigger VCF files are common.  [Here](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20130502/) is where you can get the 1000 Genomes data.
 - As for gVCFs, I have no idea.  If someone can point me in the right direction, I will add a link.

###5. How do I estimate the file size for very large numbers of samples?
Here are some general assumptions for how to calculate the size of input files.
 * Each Row (R) of a VCF files (excluding the Sample & format data ) is about 237 Bytes
 * Each SampleFormat (S) is expected to be a max of 60 Bytes
 * There are approximately [100,000](http://www.nature.com/ncomms/2015/150821/ncomms9018/fig_tab/ncomms9018_T1.html) new variant rows per sample (v)
 * There is an initial overhead of 3.2M variants found in the first sample loaded in the db (n)
 * There are 1e12 Bytes in a TB

Therefore, the number of terabytes required for a VCF file containing 100,000 whole genomes would be approximately:
![equation](http://www.sciweavers.org/tex2img.php?eq=%20%5Cfrac%7B%28NS%2BR%29%28n%2BvN%29%7D%7B1e12%7D%20%3D%20%20%5Cfrac%7B%281e%5E%7B5%7D%20%2A60%29%283.2e%5E%7B6%7D%2B1e%5E%7B5%7D%2A1e%5E%7B5%7D%29%7D%7B1e12%7D%20%3D%2060%2C000%20TB&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0
)

* This represents a worst case-scenario in which there is no missing data and there are always 100,000 new variants per sample.  However, this is just a guess, so I've also included some examples of what the sizes could be given different assumptions.
![Example Permutations](http://steven-n-hart.github.io/VariantDB_Challenge/images/Permutations.svg)