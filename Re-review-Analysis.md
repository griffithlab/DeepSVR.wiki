### Analysis of a Manual Re-review

**Notebook**: 
* [Manual Re-Reivew.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Manual%20Re-Reivew.ipynb) 

**Data**: 
* errors_dl.tsv from [data/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/clinical_analysis_data/)
* CIViC_variants_DL_FN.txt from [data/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/clinical_analysis_data/)
* CIViC_variants_DL_FP.txt from [data/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/clinical_analysis_data/)
* manual_rereview.txt from [data/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/clinical_analysis_data/)

**Summary of Analysis**:

Manual re-review results were read into the notebook. All clinical variants were pulled (n=93) and a random set of non clinical variants were pulled (n=86). The coordinates were pulled to develop the IGV screenshots for re-review. After re-review was completed, the manual re-review results were recorded in `data/manual_rereview.txt`. This file was pulled and the calls were evaluated to determine a consensus. The consensus call was compare to the original manual review and to the classifier call and the accuracy was recorded.