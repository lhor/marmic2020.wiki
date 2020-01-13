## Data download

Course data can be downloaded from /bioinf/transfer/marmic_NGS2020/. First change to your /bioinf/home/ directory. Before you download the data make sure you have enough storage in your home directory using the df command (~ XGB are needed). Then copy and paste the following rsync command. rsync efficiently transfers and synchronizes files across computer systems. Make sure you include the dot “.” at the end of the rsync command - this specifies the target location as the current directory (i.e. your home directory).
Commands:

```
$ cd /bioinf/home/<your username>
$ df -h /bioinf/home/<your username>
$ rsync -rv --bwlimit=10000 /bioinf/transfer/marmic_NGS2020 . 
```
Course lectures can be downloaded from owncloud:
https://owncloud.mpi-bremen.de/