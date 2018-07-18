### Analysis of Tumor/Normal pairs with Manual Review Validation

**Notebook**: 
* [Validation Set with Manual Review.ipynb](https://github.com/griffithlab/DeepSVR/blob/master/notebooks/Validation%20Sets%20with%20Manual%20Review.ipynb) 

**Data**: 
* training_data.pkl from [../data/](https://github.com/griffithlab/manual_review_classifier/tree/master/data)
* train.pkl files from [../data/independent_test/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/independent_test)
* call.pkl files from [../data/independent_test/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/independent_test)

**Summary of Analysis**:

Training data was read into the notebook. Germline variants in the training data were relabeled as fail. Diseases were condensed by types. Training labels were obtained for model training.

Validation training data (disease_train.pkl) with manual review was read into the notebook. Disease types were added, and reviewers were removed. Validation call data (disease_call.pkl) with manual review was read into the notebook for validation.

The deep learning model was trained using the KerasClassifier. Deep learning model predictions for the validation data with manual review were obtained. Validation data predictions from the deep learning model were indexed against the call list and AUC metrics were obtained. ROC AUC, reliability diagrams, and call distribution curves for the deep learning model were plotted using matplotlib. Re-training analysis was performed for all tumor subtypes (OSCC, FL, SCLC).
