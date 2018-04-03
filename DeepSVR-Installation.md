# Installation of manual_review_classifier repo
## Install the bam-readcount dependency

Instructions on the [bam-readcount repository](https://github.com/genome/bam-readcount#build-instructions)

`git clone https://github.com/genome/bam-readcount.git`

`cmake /path/to/bam-readcount/repo` <b>
`make`


## Install the package

`pip install deepsvr`


## Install the GRCh37 FASTA file

[GRCh37 FASTA](ftp://ftp.ensembl.org/pub/grch37/release-91/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.dna.primary_assembly.fa.gz) 


## Test installation

`prepare_manual_review_classifier_data -h`




