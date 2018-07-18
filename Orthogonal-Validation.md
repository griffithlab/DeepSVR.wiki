### Analysis of Tumor/Normal pairs with Orthogonal Validation

**Notebook**: 
* [AML31 validation analysis.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/AML31%20validation%20analysis.ipynb) 
* [Validation Set with Orthogonal Sequencing.ipynb](https://github.com/griffithlab/DeepSVR/blob/master/notebooks/Validation%20Set%20with%20Orthogonal%20Sequencing.ipynb)

**Data**: 
* training_data.pkl from [../data/](https://github.com/griffithlab/manual_review_classifier/tree/master/data)
* train.pkl from [../data/aml31/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/aml31)
* Supplemental_Dataset_3-PlatinumSnvList.tsv from [../data/aml31/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/aml31)
* Pickle files for all tumors from [../data/orthogonal_test/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/orthogonal_test/)

**Summary of Analysis**:

### 1) AML31 Analysis
Training data was read into the AML31 notebook. The AML31 case (H_KA-452198) was removed from the training data. Germline variants in the training data were relabeled as fail. Diseases were condensed by types. Training labels were obtained for model training.

AML31 data was read into the notebook. Disease types were added, and reviewers were removed. AML31 variants (platinum) were read into the notebook for validation.

The deep learning model was trained using the KerasClassifier. Deep learning model predictions for the AML31 data were obtained. AML31 predictions from the deep learning model were indexed against the platinum list and AUC metrics were obtained. The random forest learning model was trained using the RandomForestCLassifier. AML31 predictions from the random forest model were indexed against the platinum list and AUC metrics were obtained. ROC AUC curves for both models were plotted using matplotlib.

### 2) TCGA Analysis
Training data was read into the TCGA notebook. Germline variants in the training data were relabeled as fail. Diseases were condensed by types. Training labels were obtained for model training.

The deep learning model was trained using the KerasClassifier. Deep learning model predictions for the TCGA data, parsed by tumor type, were obtained. TCGA predictions from the deep learning model were indexed against recommendations by Ellrott et. al. (2018) and AUC metrics were obtained. Boxplots for sensitivity, specificity, and medial AUC were obtained. 

The TCGA data was concatentated into one large dataframe and the deep learning model was used to obtain predictions for all data. ROC AUC curves were plotted using matplotlib. A re-training analysis was performed using incremental amounts of the training data. Specifically, a random subset of 5% of the testing data was integrated into the training data and the deep learning model was re-trained. The new model was employed on the remaining data in the testing set. Improvement in AUC were plotted using matplotlib.