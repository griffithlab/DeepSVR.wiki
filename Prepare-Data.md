

### EXAMPLE: 
`mkdir test/`  
  
`deepsvr prepare_data --header --no-skip_bam_readcount -sfp DeepSVR/deepsvr/tests/test_data/prepare_data/samples.tsv -odp test/`

### OUTPUT: 

1) **Readcounts/** - directory with normal readcounts, tumor readcounts, and sites evaluated

2) **train.pkl** - features pickle file
 
3) **call.pkl** - call pickle file
