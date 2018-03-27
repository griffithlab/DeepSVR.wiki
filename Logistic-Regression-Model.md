### Analysis of Logistic Regression Model

**Notebook**: 
* [Logistic regression classifier.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Logistic%20regression%20classifier.ipynb) 

**Data**: 
* training_data.pkl from [data/ file](https://github.com/griffithlab/manual_review_classifier/tree/master/data)


**Summary of Analysis**:

Training data was read into the notebook. Validation data was removed from the training data and germline variants were relabeled as fail. Diseases were condensed by types. The features and labels were obtained from the training data and a random seed was set for reproducibility. The training data was split for cross-validation and the 2/3 of the data were used to train the model. Once the logistic regression parameters were set, the probabilities were generated and can be found in `../data/log_reg/threeclass_relu_probs.npy`. Accuracy profile, ROC curves, and reliability diagrams were created for both the internal training and the hold out test set.