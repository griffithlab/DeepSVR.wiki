# Installation of deepsvr package
*Note: Please ensure that you are running these commands using python3 or greater.*

### 1) Ensure that the repo is installed see [Repository Installation](https://github.com/griffithlab/DeepSVR/wiki/Repository-Installation)

### 2) Install the bam-readcount dependency

Instructions on installing the [bam-readcount repository](https://github.com/genome/bam-readcount#build-instructions)


### 3) Install the package

`pip install deepsvr`


### 4) Install the GRCh37 FASTA file
The classifier was built on GRCh37. To rebuild the classifier and to classify your own data, we require use of this fasta file. The following link that can used to download the genome. We recommend that you store this FASTA file in your home (~) directory.

[GRCh37 FASTA](ftp://ftp.ensembl.org/pub/grch37/release-91/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.dna.primary_assembly.fa.gz) 

If you do not store the FASTA file in the home directory, you must change the last column in data/samples.noheader.tsv to test the data (see below).

### 5) Test Commands

Create the classifier:

`createclassifier -tfp data/training_data.pkl`

***

Classify variants for a test set (tst1):

`deepsvr --no-header --no-skip_bam_readcount --sample-file-path data/samples.noheader.tsv  --solid_tumor --output-dir-path Output/`



