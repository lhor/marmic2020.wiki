## 1 - Data download

Course data can be downloaded from /bioinf/transfer/marmic_NGS2020/. In house, everyone has two home directories where you can store and work on your data. One is /home/your_username, the other is /bioinf/home/your_username. In the /home directory you have 20 GB of fast SSD storage, and in /bioinf/home you have 250 GB of slower hard disk storage. For this practical, the data is sufficiently large that we need to be working in the /bioinf/home directory.

To get the data for the course, first change to your /bioinf/home/ directory. Before you download the data make sure you have enough storage in your home directory using the df command (~ XGB are needed). Then copy and paste the following rsync command. rsync efficiently transfers and synchronizes files across computer systems. Make sure you include the dot “.” at the end of the rsync command - this specifies the target location as the current directory (i.e. your home directory).
Commands:

```
# don't forget to change your_username to your actual username
$ cd /bioinf/home/your_username
$ df -h /bioinf/home/your_username
$ rsync -rv --bwlimit=10000 /bioinf/transfer/marmic_NGS2020 . 
```
Course lectures can be downloaded from owncloud:
https://owncloud.mpi-bremen.de/

## 2 - Intro to Unix
### Some computer basics
Before you start working on a new computer it is important that you make yourself familiar with the capacities of the machine. Two important aspects in this respect are the number of CPUs and the amount of RAM available.
CPU
A central processing unit (CPU) is the electronic circuitry within a computer that carries out the instructions of a computer program by performing the basic arithmetic, logical, control and input/output (I/O) operations specified by the instructions. Some compute tasks can be parallelized among multiple CPUs. Parallel computing is a type of computation in which many calculations or the execution of processes are carried out simultaneously.
Let’s have a look how many CPUs there are on the linux-desktops:

```
$ lscpu
```

And how do you know how many of these CPUs are still free for you to use to run your program?

```
$ top
```

First you will see who is running what on the machine. You can get an idea if someone is running parallel processes (if there are many entries of the same command or if the CPUs of a single line are greater than 100% (100% indicates a single CPU is in use). It's always important to look at this before you start a job. Other people running programs will be affected by what you do, and vice versa. 

Also, look at the load averages to better understand CPU load. These are important. The linux-desktop machines have 40 CPUs/threads each. If all threads are running full speed, we expect load averages of 40. So a fully loaded single CPU = 1; 40 fully loaded CPUs = 40. This is like a crowded highway, but traffic is at least moving. If load average exceeds the full capacity (i.e. on the linux desktop the load average is greater than 40) there is a traffic jam and everyone's jobs slow down. These types of conflicts are resolved by the operating system (OS). Traffic slows down but the machine will not crash.

### RAM 

Random-access memory (RAM) is a form of computer data storage which stores frequently used program instructions to increase the general speed of a system. A RAM device allows data items to be read or written in almost the same amount of time irrespective of the physical location of data inside the memory. In contrast, on other direct-access data storage media such as hard disks, CD-RWs, DVD-RWs, the time required to read and write data varies significantly depending on their physical locations on the recording medium, due to mechanical limitations such as media rotation speeds and arm movement.
First check to see how much memory there is on your linux-desktop:
```
$ cat /proc/meminfo 
```

And to check how much memory is currently available:

```
$ free -g
```
```
       Total	used	free	shared    buff/cache	available
Mem:    125      18      23        0          84           105
Swap:    0        0      0
```

The most important number for you is the “available” memory. Make sure to only start a process if there is enough memory available. In case you are not familiar with your program observe the memory on the machine while running the program and cancel it in case it uses too much memory.  If there is too much memory used by all running processes the computer stores and retrieves data from secondary storage (disk) for use in main memory (RAM). If this is happening it will be indicated by increasing Swap numbers. This will slow down your computer and might eventually crash it.


## 3 - Quality Score and trimming

### 3.1 Inspection of sequencing files

For this section, we are going to use the 16S rRNA sequences for the samples you collected during your field work. What is the difference between FASTA and FASTQ files? Which additional information do you get in a FASTQ file?

Start by looking at the start of each the FASTQ files. Do you remember the command for it? Since we have a zipped file use zcat and pipe the output to the command.

```
$ cd ~/marmic_NGS2019/data/day_1/quality_trimming_checking/
$ zcat fastq_files/20110414.R1.raw.fastq.gz | {command}
```

How would you count the sequences contained in the FASTQ file?

```
$ zcat fastq_files/20110414.R1.raw.fastq.gz | {command}
```

### 3.2 Quality checking

Before you start working with the raw sequencing Illumina reads you should examine their quality. We will do this by using the program fastQC.

```
$ cd ~/marmNGS2018/data/day_1/quality_trimming_checking/
```

fastQC is installed in the /bioinf/software/ folder. Start by having a look at the help menu:
``$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc -h``

Run fastQC on raw Illumina files using regular expression to capture all fasta files and create an output directory:

```
$ mkdir fastQC
$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc fastq_files/*.fastq.gz -o fastQC
```

Examine the output by opening up the html file that is generated:

```
$ firefox fastQC/*html
```

What do you observe? How does the quality look at the end of the reads?

## 4. Quality trimming
<p>Based on the fastQC output the Illumina reads have quite good overall quality, which slightly decreases at the end of the reads (position 150/151). Could you think of a reason for this? (Loss of base call accuracy with increasing sequencing cycles).<p>

For removing low quality regions of the reads and potential adapter contaminations we will use the BBtool program bbduk.sh, which is great because it does both at the same time!
Examine the help menu:

```
$ /bioinf/software/bbmap/bbmap-35.14/bbduk.sh -h
```

Run bbduk.sh on your files: The ref flag refers to a directory that is a part of the bbtool software download that contains Illumina adapter sequences. TruSeq adapters comprise the most common type of Illumina adapter used in sequencing but you should know this for sure. See this SeqAnswers post about recommendations for quality filtering PE Illumina reads with bbduk.sh.
qtrim=rl (trim from right and left)
trimq=20 (minimum quality score of 20)
minlength=100 (minimum length after trimming for a read to be retained)


```
$ /bioinf/software/bbmap/bbmap-35.14/bbduk.sh in1=fastq_files/20110414.R1.raw.fastq.gz in2=fastq_files/20110414.R2.raw.fastq.gz out1=fastq_files/20110414.R1.clean.fastq.gz out2=fastq_files/20110414.R2.clean.fastq.gz ref=/bioinf/software/bbmap/bbmap-35.14/resources/truseq.fa.gz ktrim=r k=28 mink=12 hdist=1 tbo=t tpe=t qtrim=rl trimq=20 minlength=100
```

Now re-run fastqc on the quality-filtered reads and have a look at the differences.

```
$ /bioinf/software/fastqc/fastqc-0.11.4/fastqc fastq_files/*.clean.fastq.gz -o fastQC/
```