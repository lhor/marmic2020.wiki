# Anvi’o 
### Installation
Feel free to explore the anvi’o documentation (it’s really helpful) but for installation follow the instructions below not the ones on the anvi’o website!

```
http://merenlab.org/software/anvio/
```
Step 1: install miniconda if you don’t have it already:
```
$ wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
After the download is finished:
```
$ bash Miniconda3-latest-Linux-x86_64.sh
```
You will have to enter yes at least once, probably 2 times
$ source ~/.bashrc
Step 2: get anvio:
```
$ conda create -n anvio5 -c bioconda -c conda-forge anvio=5.3.0
```
Activate anvio:
```
$ conda activate anvio5
```
Anvio tutorial: In the day_2 folder on ~/marmic_NGS2019/data you’ll see a directory called anvio_example. Everything you need in order to do an analysis with anvio is in there. The mapping has already been done so don’t worry about that. <br>

Step 1: generate contigs database with anvi-gen-contigs-database <br>
Step 2: look for single copy genes with anvi-run-hmms <br>
Step 3: profile your bam files using anvi-profile <br>
Step 4: merge your profiles with anvi-merge <br>
Step 5: visualise your assembly with anvi-interactive. You have the maxbin results in the collections.tsv file, and you can visualise this as an extra layer on your anvi-interactive visualisation. To do this you need to open chrome, then go to the web address for your linux-desktop: (change X to your own linux desktop machine)<br>
```
http://linux-desktop-X.mpi-bremen.de:8080
```
For more info on the anvio metagenomic workflow, see: http://merenlab.org/2016/06/22/anvio-tutorial-v2/ 
Step 6: use anvi-summarize to summarise your bin collection - now you have all the information you need about your bins :)
