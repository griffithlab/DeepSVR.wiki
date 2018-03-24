### Analysis of a single AML case with Orthogonal Validation

**Notebook**: 
* [AML31 validation analysis.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/AML31%20validation%20analysis.ipynb) 

**Data**: 
* training_data.pkl from [data/ file](https://github.com/griffithlab/manual_review_classifier/tree/master/data)
* train.pkl from [data/aml31/ file](https://github.com/griffithlab/manual_review_classifier/tree/master/data/aml31)
* Supplemental_Dataset_3-PlatinumSnvList.tsv from [data/aml31/ file](https://github.com/griffithlab/manual_review_classifier/tree/master/data/aml31)

**Summary of Analysis**:

Training data was read into the notebook. The AML31 case (H_KA-452198) was removed from the training data. Germline variants in the training data were relabeled as fail. Diseases were condensed by types. Training labels were obtained for model training.

AML31 data was read into the notebook. Disease types were added, and reviewers were removed. AML31 variants (platinum) were read into the notebook for validation.

The deep learning model was trained using the KerasClassifier. Deep learning model predictions for the AML31 data were obtained. AML31 predictions from the deep learning model were indexed against the platinum list and AUC metrics were obtained. The random forest learning model was trained using the RandomForestCLassifier. AML31 predictions from the random forest model were indexed against the platinum list and AUC metrics were obtained. ROC AUC curves for both models were plotted using matplotlib.
