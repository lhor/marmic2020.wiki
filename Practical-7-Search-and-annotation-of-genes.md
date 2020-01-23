# Search and annotation of PULs in MAGs

For this practical, we'll be annotating some of the MAGs that you created over the last two days (preferably Flavobacteria, but you can also try Gammaproteobacteria or Verrucomicrobia if you don't mind running the risk of being disappointed). Hopefully by now you're feeling much more comfortable with command line tasks and running programs, and understanding the outputs that you get and so on. So for this practical the instructions are as follows:

1. Use prokka to provide a first annotation. If you don't have it you can use conda to install it. For prokka I recommend using the `--metagenome` option, the `--cpus` option, the `--compliant` option, and naming `--outdir` the same as the MAG but without the file extension. 
2. Download the dbCAN database from their website (you want the file dbCAN-HMMdb-v8.txt, and the hmmscan-parser tool). Use `hmmpress` to prepare the database, then `hmmscan` against the prokka generated `.faa` file of your Bacteroidetes MAG of choice. (Hint - use the `--domtblout` option to generate a formatted output file that's easier to parse later and, for convenience, use the MAG name in the output file name).
3. Search the pfam website for TonB dependent receptor and SusD profiles, and download the relevant ones (hint - download link is at the bottom of the 'Curation & model' page on pfam). You can use `cat` to write them to a single file before again using `hmmpress` and `hmmscan`.
4. See if you can think of a way to parse the prokka outputs (look at the `.tbl` and `.tsv` files), and use the `hmmparser.sh` script from the dbCAN download to parse your `hmmscan` outputs. Take a look at the parsing commands below if you get stuck.
5. If you have a nice output, try searching for a PUL! 

-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-




# Some helpful prokka parsing commands
These work for most prokka versions, but yours could be different, so look at the output and see if it looks nice. If it doesn't, you might need to look at what the columns contain in the `.tbl` and `.tsv` files.
    
    # Change $NAME for your MAG name (without the fasta extension).
    $ cat ${NAME}/${NAME}.tbl | egrep "^>|locus_tag" | tr "\n" " " | sed 's/>/\n/g' | sed 's/locus_tag//g' | sed -r 's/\s+/\t/g' | sed 's/Feature.......//'| sed 's/$/\n/' | while read line; do CONTIG=$(echo $line | sed 's/\s.*//'); echo $line | sed "s/\s/%%${CONTIG}\t/g"; done | sed 's/%%/\n/g' | uniq | awk 'NF==2' > ${NAME}/${NAME}_tmp.tbl

    $ cat ${NAME}/${NAME}.tsv | awk -v OFS='\t' -F'\t' '!seen[$1]++ { if ($5 ~ /./) print $5; else if ($5 ~ // && $4 ~ /./) print $4; else if ($5 ~ // && $4 ~ // && $3 ~ /./) print $3}' | sed '1d' | paste ${NAME}/${NAME}_tmp.tbl - > ${NAME}/${NAME}_gene_table.txt

    $ sed -i 's/^.........//' ${NAME}/${NAME}_gene_table.txt

    $ mv ${NAME}/${NAME}_gene_table.tmp ${NAME}/${NAME}_gene_table.txt

Now to add the cazymes and TonBs:

    # adjust your out.dm file extensions to match your naming for the DBcan and pfam outputs, and also the path to your hmmparser.sh script.
    # DBcan
    $ bash ~/dbCAN/hmmscan-parser.sh ${NAME}/${NAME}.out.dm > ${NAME}/${NAME}_CAZymes.tmp
    $ awk -F'\t' -v OFS='\t' 'FNR==NR{a[$3]=$1;next} { if ($2 in a) print $0,a[$2]; else print $0 "\t"}' ${NAME}/${NAME}_CAZymes.tmp ${NAME}/${NAME}_gene_table.txt | sed 's/\.hmm//' > ${NAME}/${NAME}_tmp.txt
    $ mv ${NAME}/${NAME}_tmp.txt ${NAME}/${NAME}_gene_table.txt

    # TonBs
    $ bash ~/dbCAN/hmmscan-parser.sh ${NAME}/${NAME}_TonB.out.dm > ${NAME}/${NAME}_TonB.tmp
    $ awk -F'\t' -v OFS='\t' 'FNR==NR{a[$3]=$1;next} { if ($2 in a) print $0,a[$2]; else print $0 "\t"}' ${NAME}/${NAME}_TonB.tmp ${NAME}/${NAME}_gene_table.txt > ${NAME}/${NAME}_tmp.txt
    $ mv ${NAME}/${NAME}_tmp.txt ${NAME}/${NAME}_gene_table.txt

