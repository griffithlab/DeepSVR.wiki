## Classify Your Data using the Deep Learning Model

The cli.py scripts iterates through you sample input list, prepares data, and classifies variants using model stored in `DeepSVR/data/`. The classifier requires both the `deep_learning_classifier.json` and `model.h5` to properly classify variants. This sample input list contains the sample name, the tumor BAM file, the normal BAM file, the list of variants for review, and the reference fasta file.

NOTE: You must download the reference fasta file to annotate variants. We typically use grch37.fa from [Ensembl](https://grch37.ensembl.org/downloads.html). In our example, this fasta file is stored on the home directory (e.g. ~/grch37.fa).

The cli.py script first prepares the data using PrepareData.py code. This code takes in the designated BAM files and pulls the features required as input for the classifier. The output from this processing step will be a pickle file labeled: `DeepSVR/Output/train.pkl`.

Next, the cli.py script classifies the data using the ClassifyData.py code. This code takes in the `train.pkl` file that was developed above and classifies input variants. The output from this classification step will be a comma separated file labeled: `DeepSVR/Output/predictions.csv`. This csv file will contain the variant, the classifier probability for each of the three calls, the output for the max value of the three choices, and the call as determined by the classifier.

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
* /DeepSVR/Output/readcounts folder with sample sites, normal readcounts, and tumor readcounts.

* /DeepSVR/Output/train.pkl = preprocessed data for classification
 
* /DeepSVR/Output/predictions.csv = csv file with predictions for all input variables.

### EXAMPLE: 
python3 cli.py --no-header --no-skip_bam_readcount --sample-file-path data/samples.noheader.tsv  --solid_tumor --output-dir-path output/

