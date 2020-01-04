## Nonpareil

If Nonpareil is not already available, install it using conda:

```
$ conda config --add channels defaults
$ conda config --add channels conda-forge
$ conda config --add channels bioconda
```

Activate conda and make sure Nonpareil can be executed and investigate the available options. For now, we are going to run Nonpareil as:<br>

```
$ nonpareil -s sample-name.fa -T kmer -f fasta -b sample-name -t 10
```
* Note: Nonpareil can be run using sequences in either FastA or FastQ formats (using the -f option). It can also be run using an alignment or kmer approach. The latter method is faster compared to the former. The kmer approach also includes an error correction for fastQ sequences.<br>

Each sample should take ~4-5 minutes to run using the configuration above. Each sample will generate four files: .npo, .npa, .npc, and .npl. What's the difference among them? Once the runs are done, prepare a metadata file for each sample so we can import to R and determine the average coverage values for each sample.

If you successfully installed Nonpareil, once you open R, load the library:
```
library(Nonpareil);
```

Otherwise, you can just install the needed libraries as:

```
install.packages('Nonpareil');
library(Nonpareil);
```
The function below will generate the nonpareil curves:
```
?Nonpareil.curve
```

However, it is very likely you are interested in the Nonpareil curves for more than one sample. The following option is useful in this case:

```
?Nonpareil.set
```

This functions needs a metadata file that follows this formatting (tab separated, but it could by anything supported by R). The following is an example available in Nonpareil's documentation:

```
# samples.txt
File        Name    Col
SRS063417.1.L50.npo Posterior fornix        "#FFC8C8"
SRS063287.1.L50.npo Buccal mucosa   "#FF7878"
SRS062540.1.L50.npo Tongue dorsum   "#FF0303"
SRS016335.1.L50.npo Stool   "#C8874C"
SRS015574.1.L50.npo Supragingival plaque    "#E66478"
SRS019087.1.L50.npo Anterior nares  "#DCDC82"
```
Thus, to generate the curves, I'd use the command below:

```
library(Nonpareil);
samples <- read.table('samples.txt', sep='\t', header=TRUE, as.is=TRUE);
attach(samples);
nps <- Nonpareil.set(File, col=Col, labels=Name,
	 plot.opts=list(plot.observed=FALSE));
detach(samples);
summary(nps);
```
Complete the following table using the sample name, average coverage (C), LR, LRstar, and diversity values from the 'nps' object:

| Sample  |  C | LR  | LRstar  |  diversity |
|---|---|---|---|---|
| S_20110328  |   |   |   |   |
| S_20110404  |   |   |   |   |
| S_20110407 |   |   |   |   |
| S_20110414  |   |   |   |   |
| S_20110421   |   |   |   |   |
| S_20110426  |   |   |   |   |

## MASH comparison of metagenomes from Helgoland (2011)

MASH compares sequence similarity between metagenomes/genomes/transcriptomes etc. The output is ‘Mash distance’ between two sequence sets. A higher value indicates that two sets of sequences are less similar to one another. Here we’ll compare six metagenomic datasets from samples collected at different times in 2011 at Helgoland, sequenced with Illumina. The date format is YYYYMMDD. The mash help menus aren’t all that intuitive so I’ve given you just a set of commands to use but feel free to look at the help menus if you’re interested.
Commands:<br>

```
$ mash sketch -p 10  -s 1000 -o mash_reference *fasta
```

Why is this first step necessary?

```
$ mash dist -p 10 mash_reference.msh *fasta > mash_output.txt
```
Which of the metagenomes are more similar to each other, and which are more different? What might be the biological reason for the differences? Maybe the following command can help “sort” that out:

```
$ awk '{ print $1, $2, 1-$3 }' mash_output.txt |sort -k3
```
* Pro level: Plot the distances among samples using a NMDS approach (tip: create a distance matrix and use libraries such as vegan and ecodist to produce the NDMS plot)

## Extracting and annotating 16S rRNA gene sequences from shotgun metagenomes.
We are going to extract 16S rRNA gene fragments from Illumina short-read metagenomic datasets obtained from Helgoland during 2011.

### I. Needed software.
- SortMeRNA v2.0
- RDP Classifier v2.12
- Krona Tools<br>

All the software that we are going to be using today is already compiled. We are going to compare the samples "B" and "F".

### Extracting rRNA fragments from short-read metagenomes.

For this section we will use SortMeRNA. This software is an effective strategy for extracting metagenomic 16S rRNA gene fragments. It can be also used to extract 23S, 5S, 18S, etc fragments. 
What other strategies would you use for extracting 16S rRNA gene fragments from metagenomes?
									
The commands for extracting 16S rRNA gene fragments from the two metagenomes should look like this:
```
/bioinf/software/sortmerna/sortmerna-2.0/bin/./sortmerna --reads F.1.fa --ref /bioinf/software/sortmerna/sortmerna-2.0/rRNA_databases/silva-bac-16s-id90.fasta,/bioinf/software/sortmerna/sortmerna-2.0/index/silva-bac-16s-db --fastx --aligned F.16SrRNA -v -a 10
```
Each run should take a couple of minutes.

The detected 16S rRNA gene fragments are saved in the .16SrRNA.fa files derived from each metagenomic dataset. How many sequences did you identify as 16S rRNA? Why are these numbers different? and if it was different from what you originally thought… how could you explain it?

### Annotating short 16S rRNA gene fragments using RDP classifier

The RDP classifier is a quick and efficient tool to classify 16S rRNA gene sequences but also fragments. The following command will classify the 16S rRNA gene fragments using RDP’s taxonomy for each metagenome:
```
$ java -Xmx1g -jar ~/marmic_NGS2019/software/rdp_classifier_2.12/dist/classifier.jar classify -b COGITO_mtgs_1205.16SrRNA.bootstrap -h COGITO_mtgs_1205.16SrRNA.tsv -o COGITO_mtgs_1205.16SrRNA.tsv COGITO_mtgs_1205.16SrRNA.fa
```

Explore the generated outputs. The .tsv files have a summarized taxonomical annotation for each read. Do you see differences between the two metagenomic datasets? These can be confusing to look at. We can better summarize this information using Krona charts. <br>

### Explore and analyze the annotation of the 16S rRNA gene fragments
An easier approach to visualize the taxonomical annotations is to generate Krona charts that can be opened using any web browser. To generate these charts, use the following command:
```
$ ~/marmic_NGS2019/software/KronaTools-2.7/bin/./ImportRDP.pl -o COGITO_mtgs_1206.tax.html -m 50 -c COGITO_mtgs_1206.16SrRNA.tsv
```
Explore the taxonomic composition of the microbial communities from both metagenomic samples by opening the .html files. Which are the main differences between the metagenomic datasets? 

