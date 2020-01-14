## DADA2 

DADA2 is an R package, and it's proved very difficult to install! So instead of using our normal R, we're going to use a version where we have DADA2 preinstalled. You'll find it in the course folder you downloaded earlier:

    $ /bioinf/home/your_username/marmic_NGS2020/software/R/bin/R

### 3.1 Processing our data with DADA2
First let's go back to our data directory

    > setwd("/bioinf/home/your_username/day_1/16S_amplicons/demultiplexed")

Then start dada2:

    > library(dada2)

The first parts of the process are now just preparing the files and file names. Look at the commands and the objects that are produced, and figure out what each one is doing.
    
    > path <- "."
    > fnFs <- sort(list.files(path, pattern="R1.fastq.gz", full.names = TRUE))
    > fnRs <- sort(list.files(path, pattern="R2.fastq.gz", full.names = TRUE))
    > sample.names <- sapply(strsplit(basename(fnFs), ".R"), `[`, 1)
    > filtFs <- file.path(path, "filtered", paste0(sample.names, "_F_filt.fastq.gz"))
    > filtRs <- file.path(path, "filtered", paste0(sample.names, "_R_filt.fastq.gz"))
    > names(filtFs) <- sample.names
    > names(filtRs) <- sample.names

