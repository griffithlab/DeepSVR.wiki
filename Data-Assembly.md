#### *Note: These data are not available due to compliance reasons, for more information on how data was assembled, please contact the authors*

### Assemble Data for Model Development

**Notebooks**: 
* Add project specific features.ipynb - Add disease and reviewer information to analysis
* Duplicate analysis.ipynb - Preform pairwise comparisons between mutations in every sample to ensure that samples that are duplicated between projects with not confound subsequent analysis.
* parse bam read count.ipynb - This notebook contains the parsing of the bam-readcount files along with the initial pre-processing of the training dataset.


**Data**: 
* normal.zip from `../data/file/bam-read-counts/`
 

**Summary of Analysis**:

The data assembly requires converting raw bam-readcounts into a pickle file. The pickle file was used to train the three machine learning models. Before running these notebooks, you must first unzip the raw normal.zip file in the `../data/bam-read-counts/` directory. The Add project specific features.ipynb notebook will add disease and reviewer information for each variants. Since some samples were used in multiple studies, the Duplicate analysis.ipynb notebook eliminates sample duplicates by removing all sample pairs with more than 70% co-occurrence of genomic mutations. Finally, the parse bam read count.ipynb notebook will develop a pickle file that contains all features required to train the machine learning models. The final pre-trained dataset is a pickle file called that can be found in the `../data/` directory. 
