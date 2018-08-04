## Prepare Data for Classification
`deepsvr prepare_data --help`

### USAGE: deepsvr classify_data [OPTIONS]

| command  | full command  | type         |  description |
|----------|---------------|--------------|--------------|
| -h       | --help        |              | Show this message and exit.  |
|          | --header <br> --no-header  |   | Specify the pickle file produced by the 'prepare_data' command to be used to train a new classifier.    |
|          |  --skip_bam_readcount <br> --no-skip_bam_readcount |   | If bam readcount files already exist in output directory as a result of a prior run of the prepare_data command, skip the bam-readcount step  |
| -sfp     |  --samples-file-path | TEXT  | File path of tsv file with sample information. File should have the following columns in order: sample_name, tumor_bam_path, normal_bam_path, manual_review_file_path, reviewer, solid_tumor, reference_genome_fasta_file_path. If the reviewer is specified in the manual review file or not available for the dataset leave the column blank.The manual review file should have the following columns in order: chromosome, start, stop, reference, variant, call, tag, notes, reviewer. For the manual review file the reviewer column is optional. The solid tumor column should be 0 or 1, 0 denotes a blood based tumor and 1 a solid tumor. Labels need to match above. |
| -odp     |  --output-dir-path |  TEXT | Specify output directory: Readcount files and compressed pandas dataframe will be output here (default:~/training_data)  |

### EXAMPLE: 
`mkdir test/`  

`deepsvr prepare_data --header --no-skip_bam_readcount -sfp DeepSVR/deepsvr/tests/test_data/prepare_data/samples.tsv -odp test/`

### OUTPUT: 

1) **Readcounts/** - directory with normal readcounts, tumor readcounts, and sites evaluated

2) **train.pkl** - features pickle file
 
3) **call.pkl** - call pickle file

4) **tst1.review.one_based**

