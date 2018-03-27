### Assemble Data for Model Development

**Notebooks**: 
* [Add project specific features.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Add%20project%20specific%20features.ipynb) - 
Add disease and reviewer information to analysis
* [Duplicate analysis.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Duplicate%20analysis.ipynb) - 
Preform pairwise comparisons between mutations in every sample to ensure that samples that are duplicated between projects with not confound subsequent analysis.
* [parse bam read count.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/parse%20bam%20read%20count.ipynb) - 
This notebook contains the parsing of the bam-readcount files along with the initial pre-processing of the training dataset.


**Data**: 
* normal.zip from [../data/ file/ bam-read-counts/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/bam-read-counts)
 

**Summary of Analysis**:

The data assembly requires converting raw bam-readcounts into a pickle file called [training_data.pkl](https://github.com/griffithlab/manual_review_classifier/blob/master/data/training_data.pkl), which can be found in the `../data/` directory in this repository. Before running these notebooks, you must first unzip the raw [normal.zip file](https://github.com/griffithlab/manual_review_classifier/tree/master/data/bam-read-counts) in the `../data/bam-read-counts/` directory. 
