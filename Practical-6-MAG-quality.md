# Completeness and Contamination using checkM

One way of checking the quality of your bins is to look at the presence/absence/duplication of single-copy marker genes in the respective bins. There are several sets of single-copy marker genes used by different programs. Today we will show you an example using the program checkM. A nice feature of checkM is that in addition to the estimation of completeness and contamination it will place your bins in a reference phylogenomic tree. From that, you will directly get information about the approximate taxonomic classification of your bins. Unfortunately, checkM is not easy to install but it is almost installed in the servers. We need to add a bit more files to make it work first. We first need to download the database to a local folder. MAKE SURE you are in a folder with enough space for the database and for a bunch of files that we will be generating.<br>

First, let's download the database from source:
```
$ wget https://data.ace.uq.edu.au/public/CheckM_databases/checkm_data_2015_01_16.tar.gz

$ tar xzvf checkm_data_2015_01_16.tar.gz
```
After the files are unpacked, you need to tell checkM that you have the database available:

```
$ checkm data setRoot <database location>
```

If everything went well you should be able to run checkM on your generated bins using a command like this one:

```
$ checkm lineage_wf -f checkM_MaxBin_output_all/checkm_MaxBin.txt --tab_table -x fasta -t 10 --pplacer_threads 10 <folder with bins> <output location>
```
If things went well after a couple of minutes you should be able to start analyzing the generated MAGs.
See a part of the output file (~/marmic_NGS2019/data/day_3/checkM_MaxBin_output/checkM_MaxBin.txt) below:
```
Bin Id  Marker lineage  # genomes       # markers       # marker sets   0       1       2       3       4       5+      Completeness    Contamination   Strain heterogeneity
ACF_bins.001    o__Rickettsiales (UID3809)      83      324     211     145     175     4       0       0       0       50.38   1.03    75.00
ACF_bins.002    k__Bacteria (UID203)    5449    99      53      80      19      0       0       0       0       27.67   0.00    0.00
ACF_bins.003    k__Bacteria (UID203)    5449    99      53      89      6       4       0       0       0       10.12   0.69    75.00
ACF_bins.004    o__Rickettsiales (UID3809)      83      324     211     130     130     58      6       0       0       56.95   22.74   36.84
```
What do you think about the quality of these bins? 
After refining these bins using anvi’o we have in total four bins. The checkM results for these look like this:
```
$ checkm lineage_wf -f checkM_MaxBin_refined_output/checkm_MaxBin_refined.txt --tab_table -x fa -t 16 --pplacer_threads 16 checkM_MaxBin_refined/ checkM_MaxBin_refined_output/
```
See a part of the output file (~/marmic_NGS2019/data/day_3/checkM_MaxBin_refined_output/checkM_MaxBin_refined.txt) below:
```
Bin_Id	Marker_lineage	#genomes	#markers	#marker_sets	Completeness	Contamination	Strain_heterogeneity
Bin_1-contigs	s__algicola(UID2847)		33	496	263	92.74	0.39	40.00
Bin_2-contigs	k__Bacteria(UID1453)		901	171	117	69.37	0.00	0.00
Bin_3-contigs	p__Euryarchaeota(UID3)	148	188	125	85.33	0.00	0.00
Bin_4-contigs	k__Archaea(UID2)		207	145	103	13.27	0.00	0.00

```
Based on checkM genome tree (~/marmic_NGS2019/data/day_3/checkM_MaxBin_refined_output/storage/tree/checkM_MaxBin_refined.arb) the “closest” relatives in the checkM tree are:
```
Bin_1-contigs - IMG_640963037: Ulvibacter sp. SCB49
Bin_2-contigs - IMG_2509276065 (quite distant): Deinococcus peraridilitoris KR-200, DSM 19664
Bin_3-contigs - IMG_2518645582: Methanomassiliicoccus luminyensis B10
Bin_4-contigs - IMG_641228499: Nitrosopumilus maritimus SCM1
```
Alternatively, you could also evaluate the completeness and contamination of MAGs by finding ‘essential’ protein sequences. Take a look at the ‘HMM.essential.rb’ script found in the course folder. This script is part of larger collection of tools available at https://github.com/lmrodriguezr/enveomics. If you are interested in doing other meta(genomic) analyses, you will find many other useful scripts in this repository. 

In order to run this script, we first need to have protein sequences of the respective reference genomes and the bins. We will use the gene prediction software Prodigal for this. First have a look at the help menu: <br>
```
$ /bioinf/software/Prodigal/Prodigal-2.6.2/prodigal -h
```
Can you figure out how to run it? Once you have your protein translations you are ready. Use the HMM.essential.rb script and compare the completeness/contamination to the values you previously obtained using checkM. Why do you think these values are not the same?

# Quality
## Anvi’o 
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
Step 2: look for single-copy genes with anvi-run-hmms <br>
Step 3: profile your bam files using anvi-profile <br>
Step 4: merge your profiles with anvi-merge <br>
Step 5: visualize your assembly with anvi-interactive. You have the maxbin results in the collections.tsv file, and you can visualize this as an extra layer on your anvi-interactive visualization. To do this you need to open chrome, then go to the web address for your linux-desktop: (change X to your own linux desktop machine)<br>
```
http://linux-desktop-X.mpi-bremen.de:8080
```
For more info on the anvio metagenomic workflow, see: http://merenlab.org/2016/06/22/anvio-tutorial-v2/ 
Step 6: use anvi-summarize to summarise your bin collection - now you have all the information you need about your bins :)


## ANI and AAI

For checking relatedness among genomes/MAGs, we will perform pairwise average nucleotide identity (ANI) and average amino acid identity (AAI) comparisons. For instance, the former values are good to measure if two or more (draft) genomes belong to the same species. The genome fasta-files of the “closest” relatives to the bins can be found here:
~/marmic_NGS2019/data/day_3/reference_genomes_based_on_checkM_tree/

Compare AAI values among MAGs by running the aai.rb script: 
```
$ ~/marmic_NGS2019/software/aai.rb -1 {Predicted protein sequences for genome 1} -2 {Predicted protein sequences for genomes 2}
``` 
For ANI calculations, we can just run the ani.rb script using the genomic sequences (i.e., don’t need to predict genes)
```
$ ~/marmic_NGS2019/software/ani.rb -1 {Genome 1} -2 {Genomes 2} 
```
Feel free to explore other options available in the ani.rb and aai.rb script.
What can you say about the possible level of novelty of these bins? What is the level of relatedness between the bins and references detected by checkM?
