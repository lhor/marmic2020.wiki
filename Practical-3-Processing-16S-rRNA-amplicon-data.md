## DADA2 

Before we begin, there's one thing we need to download, which is the formatted silva database used by DADA2 to assign taxonomy. 

    $ cd /bioinf/home/your_username/day_1/16S_amplicons/demultiplexed
    $ wget https://zenodo.org/record/1172783/files/silva_nr_v132_train_set.fa.gz?download=1

### 3.1 Processing our data with DADA2
Now to get going with DADA2. DADA2 is a very large software with an entire integrated pipeline that takes raw reads (minus primers and barcodes) as input. It also needs lots of dependencies to do all of it's things. So in order to avoid wasting several hours installing it, I have a version of R with everything installed that you'll be using for this practical. 

    $ /home/tfrancis/R-3.6.2/bin/R

and if you're not already there, go to the data:

    > setwd("/bioinf/home/your_username/day_1/16S_amplicons/demultiplexed")

Then start dada2:

    > library(dada2)

The first parts of the process are now just preparing the files and file names. Look at the commands and the objects that are produced, and figure out what each one is doing.
    
    > path <- "."
    > fnFs <- sort(list.files(path, pattern="R1.fastq.gz", full.names = TRUE))
    > fnRs <- sort(list.files(path, pattern="R2.fastq.gz", full.names = TRUE))

What are fnFs and fnRs? Think about why we might want to make lists of files. (Remember how we used loops earlier to cycle through lists of files. Maybe in R we won't need to use a loop if we have a vector of items)

    > sample.names <- sapply(strsplit(basename(fnFs), ".R"), `[`, 1)

This one's a bit funny syntactically. Use the ? to try and figure out what sapply does. The oddest bit is that single square bracket '['. In R, the square bracket is actually a function much like '+' and '-'! It's actually the subset function here. 

Now we have our file names, we can look at the quality values of the reads:

    > plotQualityProfile(fnFs[1:2])

Modify the above to look at the other samples, and also to look at the reverse reads too. How are the scores different between read 1 and read 2? 

Next we want to make file paths for the filtering and trimming step that will be coming up.

    > filtFs <- file.path(path, "filtered", paste0(sample.names, "_F_filt.fastq.gz"))
    > filtRs <- file.path(path, "filtered", paste0(sample.names, "_R_filt.fastq.gz"))
    > names(filtFs) <- sample.names
    > names(filtRs) <- sample.names


Now we move on to actually filtering and quality trimming our reads. Again use ? to see what filterAndTrim does, and what the various options are here. 

    > out <-  filterAndTrim(fnFs, filtFs, fnRs, filtRs, maxN=0, maxEE=c(5,5), compress=TRUE, multithread=8)

What is maxEE? Feel free to try out other options like truncQ and truncLen to see if they change the output. 
Take a look at what's in the 'out' object and see how it's affected by different trimming parameters.

Now we need to learn the error rates of our data. From the DADA2 documentation:
"The DADA2 algorithm makes use of a parametric error model (err) and every amplicon dataset has a different set of error rates. The `learnErrors` method learns this error model from the data, by alternating estimation of the error rates and inference of sample composition until they converge on a jointly consistent solution. As in many machine-learning problems, the algorithm must begin with an initial guess, for which the maximum possible error rates in this data are used (the error rates if only the most abundant sequence is correct and all the rest are errors)."

    > errF <- learnErrors(filtFs, multithread=8)
    > errR <- learnErrors(filtFs, multithread=8)

Now we have these errors estimated, we can plot them to see if they're reasonable (try both forward and reverse reads):

    > plotErrors(errF, nominalQ=TRUE)

We saw this in the lecture, but now the estimated errors (black dots and line) might look a bit different. The main reason for this is that our sequences only have seven quality scores associated with them (40, 38, 32, 27, 22, 13, 0), rather than the full 43. This shouldn't make a big difference to our end results though, because 16S amplicon data is generally pretty robust.




