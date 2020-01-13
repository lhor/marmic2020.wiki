## 1 - Quality Scores

### 1.1 Inspection of sequencing files

For this section, we're going to use the 16S rRNA gene sequences for the samples you collected during your field work on Sylt. What is the difference between FASTA and FASTQ files? Which additional information do you get in a FASTQ file? 

Start by looking at the start of each the FASTQ files. Do you remember the command for it? Since we have a zipped file use zcat and pipe the output to the command.

```
$ cd /bioinf/home/your_username/marmic_NGS2019/data/day_1/16S_amplicons/
$ zcat fastq_files/4419_A_run634_TCAGACGA_S4_L001_R1_001.fastq.gz | {command}
```

How would you count the sequences contained in the FASTQ file?

```
$ zcat fastq_files/4419_A_run634_TCAGACGA_S4_L001_R1_001.fastq.gz | {command}
```

### 1.2 Quality checking

Before you start working with the raw sequencing Illumina reads you should examine their quality. We will do this by using the program fastQC.

fastQC is installed in the /bioinf/software/ folder. Start by having a look at the help menu:
``$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc -h``

Run fastQC on raw Illumina files using a regular expression to capture all fasta files and create an output directory:

```
$ mkdir fastQC
$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc fastq_files/*.fastq.gz -o fastQC
```

Examine the output by opening up the html file that is generated:

```
$ firefox fastQC/*html
```

What do you observe? How does the quality look at the end of the reads? What explanation can you give for the patterns you see?

## 2. Demultiplexing and removing PCR primers
There's going to be a bunch of steps here, and you should try to understand the logic of what each one is doing. It's likely to be new to you though so don't get too bogged down in all of it. Just remember that if you have a problem similar to this one (and you almost certainly will at some point), you have an example here that can help and you'll have experience working through it step by step.

### 2.1 What data are we using?
When you prepared your samples on Sylt, you used barcoded forward primers in the amplification step. Remind yourself why you needed the barcodes. How does this relate to the data files you now have? What is the most likely difference between the two pairs of files (when the only difference in the file names is that one is L001 and the other L002)?
Since we want to process all the data together, we can go ahead and combine the files using cat:

    $ cat 4419_A_run634_TCAGACGA_S4_L001_R1_001.fastq.gz 4419_A_run634_TCAGACGA_S4_L002_R1_001.fastq.gz > combined.R1.fastq.gz
    $ cat 4419_A_run634_TCAGACGA_S4_L001_R2_001.fastq.gz 4419_A_run634_TCAGACGA_S4_L002_R2_001.fastq.gz > combined.R2.fastq.gz

### 2.2 Demultiplexing reads and trimming primers
Now we have all the reads together, we need to separate out which ones belong to which samples. We can combine this with trimming our forward and reverse primers using a program called cutadapt. First things first, let's look at the help menu:

    $ /bioinf/software/cutadapt/cutadapt-1.15_slv/bin/cutadapt -h

Look at the information for the -a and -g options, and think about what that should mean for your sequences. (Remember your sequences are oriented 'forwards', i.e. 5' to 3'). Consider how we could use this program to find our barcodes, and don't forget we have paired reads. 

Since we have lots of barcodes to find, it would be annoying to go through one by one running the program. So we'll use a loop to do this. Loops in bash take the form

    $ for i in variables; do
    $   echo $i
    $ done

We will substitute variables for our barcodes, and in our commands, we'll run cutadapt to find and trim the primers and barcodes, and write the demultiplexed reads to individual files for each barcode. The sequence of our forward primers is CCTACGGGNGGCWGCAG, while the reverse primer is GACTACHVGGGTATCTAATCC. We'll need to append the barcode sequence to the 5' end of the forward primer. 
Since we're demultiplexing, we want to be really conservative about how we match and trim the sequences, which means we'll also use the -e and -O options. Take a look at the help menu and try to figure out why we need them. We can also use parallelism to speed things up using the -j option.

Another interesting quirk of our data is that about 50% of the time the R1 and R2 designations are the wrong way round (i.e. the 5' end of our amplicon sequence is at the start of R2, and the 3' end at the end of R1). This means we need to run cutadapt twice, to find both correctly oriented and incorrectly oriented read pairs.

Here we go! First make a directory for the demultiplexed reads, then find the correctly oriented reads
    
    $ mkdir demultiplexed
    $ for i in ACGTAC ACTGCA AGAGTC AGCTGA CACAGT CAGTCA CATGAC CGATAT CGCGCG GACTAG GAGATC GATCGA; do
    $   /bioinf/software/cutadapt/cutadapt-1.15_slv/bin/cutadapt -g ${i}CCTACGGGNGGCWGCAG -G GACTACHVGGGTATCTAATCC -e 0 -O 23 -j 8 --discard-untrimmed -o demultiplexed/${i}.R1.for.fastq.gz -p demultiplexed/${i}.R2.for.fastq.gz combined.R1.fastq.gz combined.R2.fastq.gz
    $ done

Now we do the same, but with the input files the other way round:

    # note we also change the output file names so we don't overwrite what we just created
    $ for i in ACGTAC ACTGCA AGAGTC AGCTGA CACAGT CAGTCA CATGAC CGATAT CGCGCG GACTAG GAGATC GATCGA; do
    $   /bioinf/software/cutadapt/cutadapt-1.15_slv/bin/cutadapt -g ${i}CCTACGGGNGGCWGCAG -G GACTACHVGGGTATCTAATCC -e 0 -O 23 -j 8 --discard-untrimmed -o demultiplexed/${i}.R1.rev.fastq.gz -p demultiplexed/${i}.R2.rev.fastq.gz combined.R2.fastq.gz combined.R1.fastq.gz
    $ done

Now we have a lot of files! Have a look in the demultiplexed/ directory to see for yourself.
Let's merge the ones that were the wrong way round and the ones that were the right way round.

    $ for i in ACGTAC ACTGCA AGAGTC AGCTGA CACAGT CAGTCA CATGAC CGATAT CGCGCG GACTAG GAGATC GATCGA; do
    $   cat demultiplexed/${i}.R1.for.fastq.gz demultiplexed/${i}.R1.rev.fastq.gz > demultiplexed/${i}.R1.fastq.gz;
    $   cat demultiplexed/${i}.R2.for.fastq.gz demultiplexed/${i}.R2.rev.fastq.gz > demultiplexed/${i}.R2.fastq.gz;
    $   rm demultiplexed/*for.fastq.gz demultiplexed/*rev.fastq.gz
    $ done

### 2.3 Making the output useful for humans
Hooray! Now we have read pairs for each of our samples. But the names are kind of unhelpful. You have the correct names in the sample.names file. Let's rename the demultiplexed files to the sample names. 
To do this we'll use a different loop syntax in bash to allow us to use both the parts of the sample.names file.

    $ cat sample.names | while read line; do
    $  NAME=$( echo $line | awk '{ print $1 }' ); # create the $NAME variable and assign the sample name
    $  BARCODE=$( echo $line | awk '{ print $2 }' ); # assign the barcode to $BARCODE
    $  mv demultiplexed/${BARCODE}.R1.fastq.gz demultiplexed/${NAME}.R1.fastq.gz;
    $  mv demultiplexed/${BARCODE}.R2.fastq.gz demultiplexed/${NAME}.R2.fastq.gz;
    $ done

Now take a look at your demultiplexed/ directory! :)





