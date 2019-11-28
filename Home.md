# Welcome to the marmic2020 wiki!

On this page, you will find the activities prepared for the Metagenomics section of the Molecol. 

# Practical sessions

## Data download
Course data can be downloaded from /bioinf/transfer/marmic_NGS2020/. First change to your home directory. Before you download the data make sure you have enough storage in your home directory using the df command (~ XGB are needed). Then copy and paste the following rsync command. rsync efficiently transfers and synchronizes files across computer systems. Make sure you include the dot “.” at the end of the rsync command - this specifies the target location as the current directory (i.e. your home directory).<br>
Commands:<br>
``$ cd ~``<br>
``$ df -h ~``<br>
``$ rsync -rv --bwlimit=10000 /bioinf/transfer/marmic_NGS2020 . ``<br>


Course lectures can be downloaded from owncloud:
https://owncloud.mpi-bremen.de/

# Monday

## Intro to Unix
## Quality Score and trimming
### File formatting
Inspection of sequencing files:<br>
What is the difference between FASTA and FASTQ files? Which additional information do you get in a FASTQ file?<br>
Start by looking at the start of each the FASTQ files. Do you remember the command for it? Since we have a zipped file use zcat and pipe the output to the command.<br>   
``$ cd ~/marmic_NGS2019/data/day_1/quality_trimming_checking/
$ zcat fastq_files/20110414.R1.raw.fastq.gz | {command}``<br>
How would you count the sequences contained in the FASTQ file?<br>
``$ zcat fastq_files/20110414.R1.raw.fastq.gz | {command}``

Quality checking
Before you start working with the raw sequencing Illumina reads you should examine their quality. We will do this by using the program fastQC.
$ cd ~/marmNGS2018/data/day_1/quality_trimming_checking/
fastQC is installed in the /bioinf/software/ folder. Start by having a look at the help menu:
$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc -h


Run fastQC on raw Illumina files using regular expression to capture all fasta files and create an output directory:
$ mkdir fastQC
$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc fastq_files/*.fastq.gz -o fastQC 
Examine the output by opening up the html file that is generated:
$ firefox fastQC/*html

What do you observe? How does the quality look at the end of the reads?

Quality trimming
Based on the fastQC output the Illumina reads have quite good overall quality, which slightly decreases at the end of the reads (position 150/151). Could you think of a reason for this? (Loss of base call accuracy with increasing sequencing cycles) For removing low quality regions of the reads and potential adapter contaminations we will use the BBtool program bbduk.sh, which is great because it does both at the same time!
Examine the help menu:
$ /bioinf/software/bbmap/bbmap-35.14/bbduk.sh -h


Run bbduk.sh on your files: The ref flag refers to a directory that is a part of the bbtool software download that contains Illumina adapter sequences. TruSeq adapters comprise the most common type of Illumina adapter used in sequencing but you should know this for sure. See this SeqAnswers post about recommendations for quality filtering PE Illumina reads with bbduk.sh.
qtrim=rl (trim from right and left)
trimq=20 (minimum quality score of 20)
minlength=100 (minimum length after trimming for a read to be retained)


$ /bioinf/software/bbmap/bbmap-35.14/bbduk.sh in1=fastq_files/20110414.R1.raw.fastq.gz in2=fastq_files/20110414.R2.raw.fastq.gz out1=fastq_files/20110414.R1.clean.fastq.gz out2=fastq_files/20110414.R2.clean.fastq.gz ref=/bioinf/software/bbmap/bbmap-35.14/resources/truseq.fa.gz ktrim=r k=28 mink=12 hdist=1 tbo=t tpe=t qtrim=rl trimq=20 minlength=100
Now re-run fastqc on the quality-filtered reads and have a look at the differences. 
$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc fastq_files/*.clean.fastq.gz -o fastQC/


### Processing of 16S rRNA sequences

# Tuesday

# Wednesday

# Thursday

# Friday


