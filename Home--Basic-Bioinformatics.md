# Welcome to the Bioinformatics-Westlake wiki!
***
## Preparation

1. You need a Shell!

For Windows Users

You got two options(if one of them works it should be fine):

~Option A (our solution in 2020):
Use PowerShell (It is pre-installed in Windows 7 and newer systems).
* To [check](https://www.tenforums.com/tutorials/25581-open-windows-powershell-windows-10-a.html?__cf_chl_jschl_tk__=a39a33933a761935dfe33b1fae5e3bfea2dba277-1577418719-0-AYsC-yugSOkKsR2CC6aG9pk9_1lN1ULdvcD05iyv5MsVfoT2X_7j-m5sA0UNyC1tLBAUfYMum4r8aARt9nRiVX3Eqpxiy5kx4Zu9_79m0brj1rAieylwtbBPsOVdfS3XE3lXrmRReREyh4zQMhwDOjy4SDCzFNugLW0epS72rs54KXqsbMdJaXMS4PnsITii1dpVXK_-YCWT9Oq0cbfET6lfmnfFnNlIqal3Y5XDpE8Lg3L-Q43oCwxjHFisBxSndgYPqs2BsX8KchIJOUR0VYwriJe1NHoeILApq7MEHOxwaPIDn5yPm2TDY3DYLUyfgMwxCYUWvQX2dRCvjZUrK7g) if you have Powershell.
* To [install](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-6) PowerShell in case you don't have one.

~Option B (recommended):
[Running Ubuntu on Windows 10](https://ubuntu.com/tutorials/ubuntu-on-windows#1-overview) ([Chinese](https://www.cnblogs.com/fander/p/10551391.html))

* ~~(Or install [Putty](https://putty.org) if you just want to do everything through server.)~~

For Mac Users

You got a [build-in terminal](https://support.apple.com/guide/terminal/welcome/mac).


2. To test if it worked, open a terminal and try
* `ssh yourname@172.16.43.55 `
* Type in your password
* `exit`


3. Install [FileZilla](https://filezilla-project.org/download.php?type=client) clients based on you system!


4. Open FileZilla and establish a link to our server(172.16.43.55) via a SFTP protocol.


***

Let's roll out!

## Part I Shell Basic
[Introducing the Shell from Software Carpentry](http://swcarpentry.github.io/shell-novice/)
1. [Introducing the Shell](http://swcarpentry.github.io/shell-novice/01-intro/)
2. [Navigating Files and Directories](http://swcarpentry.github.io/shell-novice/02-filedir/)
3. [Working With Files and Directories](http://swcarpentry.github.io/shell-novice/03-create/)
4. In class practice for absolute and relative filesystem.

A [cheatsheet](http://cheatsheetworld.com/programming/unix-linux-cheat-sheet/) that might help you remember basic commands.
***

## Part II BLAST and HMMER

* Run a [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) and a [HMMER](https://www.ebi.ac.uk/Tools/hmmer/) search on line first.
### BLAST
1. Set up a database

Blast will read words before first `SPACE` as IDs and the IDs should not be too long!

* So you may consider use `sed -i youralignment.fa -e 's/A/B/g'` for some substitution(A to B).

* And get rid of unnecessary information after `SPACE` 

`sed -e 's/^\(>[^[:space:]]*\).*/\1/' longID.fasta > shortID.fasta`

* Then we can run

`makeblastdb -in yourproteins.fasta -dbtype prot -parse_seqids -hash_index -out yourdatabase`

2. Run your BLAST locally

`blastp -query yourquery.txt -db yourdatabase -evalue 1e-10 -out yourblastoutput -outfmt 6 -num_alignments 1000 -num_threads 6`

3. Information in [Format 6](https://bioinformaticsonline.com/pages/view/37198/understanding-blastn-output-format-6).

4. Extract match region

`awk '{print $2 "\t" $9 "\t" $10}' yourblastoutput.fa > startandend.bed`

5. You need [bedtools](https://bedtools.readthedocs.io/en/latest/).

`bedtools getfasta -fi yourdatabase -bed startandend.bed -fo matchregion.fa`

### HMMER

1. Get your query profile from [Pfam](http://pfam.xfam.org) first.

2. Create your dataset

`esl-sfetch --index yourdataset.fasta`

3. Run your HMMSEARCH

`hmmsearch --domE 1e-5 --domtblout yourhits.dtbl yourqueryprofile.hmm yourdataset.fasta`

4. Extract match region

`grep -v "^#" yourhits.dtbl | awk '{print "/"0"-"1, 0, 1, }' | esl-sfetch -Cf yourdataset.fasta - > matchregion.fa`

***

## Part III MAFFT

* Run a [MAFFT](https://mafft.cbrc.jp/alignment/server/) online first.

1. Run MAFFT in interactive mode on local server.

`mafft`

2. Read [manual and tips](https://mafft.cbrc.jp/alignment/software/) if you are in trouble. 

***

## Part IV FastTree

* All about [FastTree](http://www.microbesonline.org/fasttree/).

`sed -i youralignment.fa -e 's/:/_/g'`

* Run Fasttree

`fasttree youralignment.fa > yourtree.newick`

***

## Part V iTOL

1. Register an [iTOL](https://itol.embl.de) account first.

2. Upload your newick tree and edit it.

3. Save your tree and share it with your colleagues.

***

## Appendix I antiSMASH

* Run a [antiSMASH](https://antismash.secondarymetabolites.org/#!/start) online first.

### Run antismash on our server

1. Go to your default directory and enter ‘as5env‘ virtual environment by typing 

`source as5env/bin/activate`

2. Run antiSMASH following [guide](https://docs.antismash.secondarymetabolites.org/command_line/).

`antismash yourdata.gbk`

3. Quit ‘as5env‘ virtual environment by typing `deactivate`

***

## Appendix II BiG-SCAPE and CORASON

Read the tutorial on [site](https://bigscape-corason.secondarymetabolites.org/tutorial/index.html).

***

## References

EPP 622 [Bioinformatics Applications Course](https://github.com/mestato/epp622/wiki) by Dr. Meg Staton at UTK
