# Assembly

For the assembly of the metagenomic samples we are going to use megahit. Be sure to also check out other assemblers such as IDBA-ud and learn more about from class' notes.

First, make sure it is available in your machine otherwise you can install it using conda:

```
$ conda install -c bioconda megahit
```
Or download the binaries directly from here:
```
$ wget https://github.com/voutcn/megahit/releases/download/v1.2.9/MEGAHIT-1.2.9-Linux-x86_64-static.tar.gz
$ tar zvxf MEGAHIT-1.2.9-Linux-x86_64-static.tar.gz
```

After the installation, explore the options available. First, we are going to assemble each metagenomic sample independently and also as a co-assembly depending on their sampling date or bloom stage.<br>

Now we can run megahit as follows:

```
$ megahit -1 sample.1.fa -2 sample.2.fa -o $sample -t 12 --min-contig-len 500
```
The assembly of independent samples should take ~ 1hr. Once you have an assembly, you can use the stats.sh program from bbmap (/bioinf/software/bbmap) on the contigs file to get some basic information about it. We are also going to test co-assemblies. How would you do the co-assembly of metagenomic samples?<br>

Have a look at the stats, what are the N50 and L50 values? How many contigs do you have? What’s the total length of the assembly? Put your results in the table below and we can compare.

| sample  | # of contigs  | N50 bp  | L50  | Assembly length bp  |  Longest contig bp |
|---|---|---|---|---|---|
| A  |   |   |   |   |   |
| B  |   |   |   |   |   |
| C  |   |   |   |   |   |
| D  |   |   |   |   |   |
| E  |   |   |   |   |   |
| F  |   |   |   |   |   |
| ACF  | 245,294 | 1,792 | 33,621 | 344,377,223 | 214,729 |
| BDE  | 279,903 | 1,506 | 45,279 | 361,373,736 | 244,986 |

# Mapping and binning
 
We’ll be using MaxBin to do the binning. MaxBin runs in a single command that includes the mapping step (using bowtie2), and the prediction of marker genes for estimation of completeness (using FragGeneScan).<br>

First we need to set the dependencies for MaxBin - bowtie, fraggenescan, hmmer, and idba:

```
$ export PATH=/bioinf/software/fraggenescan/fraggenescan-1.19:/bioinf/software/bowtie2/bowtie2-2.2.4:/bioinf/software/idba/idba-1.1.1/bin:/bioinf/software/hmmer/hmmer-3.1b2/bin:$PATH
```
Next you can run MaxBin. Use 

```
$ ~/marmic_NGS2019/software/MaxBin-2.2.4/run_MaxBin.pl -min_contig_length 1500 -thread 10

```
... and the reads we used for the assembly. Don’t use more than 4 threads.<br>

What did we get as an output from MaxBin? Try to run stats.sh on your bins like we did before for the assembly and see what you think of the output. Think about what we know and what we don’t know about these bins; we’ll talk more tomorrow about how we can check that we’ve recovered the genomes that were in the original dataset and how we can further investigate them.



