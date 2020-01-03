# Practical session 3: Assembly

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

Now we can run IDBA_UD as follows:

```
$ megahit -1 sample.1.fa -2 sample.2.fa -o $sample -t 12 --min-contig-len 500
```
The assembly of independent samples should take ~ 1hr. Once you have an assembly, you can use the stats.sh program from bbmap (/bioinf/software/bbmap) on the contigs file to get some basic information about it. We are also going to test co-assemblies. How would you do the co-assembly of metagenomic samples?<br>

Now you have explored the statistics for each assembly, let's fill in the following table:

| sample  | # of contigs  | N50 bp  | L50  | Assembly length bp  |  Longest contig bp |
|---|---|---|---|---|---|
| A  |   |   |   |   |   |
| B  |   |   |   |   |   |
| C  |   |   |   |   |   |
| D  |   |   |   |   |   |
| E  |   |   |   |   |   |
| F  |   |   |   |   |   |
| ACF  |   |   |   |   |   |
| BDE  |   |   |   |   |   |




