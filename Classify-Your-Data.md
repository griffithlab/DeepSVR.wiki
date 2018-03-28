## Classify Your Data using the Deep Learning Model

### USAGE:
python3 cli.py \<header?> \<bam-readcounts?> \<sample file path> \<solid tumor?> \<output path>

* \<header?> = if the sample file path has a head put --header else put --no-header

* \<bam-readcounts?> = if the samples in the sample file path require bam readcounds to be run (i.e. this is the first time you are running your samples through the classifier) then put --no-skip_bam_readcount else put --skip_bam_readcount

* \<sample file path> = sample file path should direct you to a tab-separated file with the following columns:
  [sample_name	tumor_bam	normal_bam	manual_review	reviewer	disease	reference_fasta_file_path]
  sample_name = unique identifier
  tumor_bam = path for *.bam file to pull the bam-readcounts for the tumor sample
  normal_bam = path for *.bam file to pull the bam-readcounts for the normal sample
  manual_review = .BED or .BED-like file that has chromosome, start, stop, ref, var for all variants requiring classification
  reviewer = put your individual name
  disease = put disease of sample being analyzed
  reference_fasta_file_path = point to where the GCRH37.fa is housed on your computer (you need to download this remotely)

* \<solid tumor> = if the samples being analyzed are solid tumors, put --solid_tumor else put --no-solid_tumor
  
* \<output path> = create an output path for your files

### OUTPUT:


### EXAMPLE: 
python3 cli.py --no-header --no-skip_bam_readcount --samples-file-path /Users/ebarnell/manual_review_classifier/manual_review_classifier/tests/test_data/samples.noheader.tsv  --solid_tumor --output-dir-path output/

