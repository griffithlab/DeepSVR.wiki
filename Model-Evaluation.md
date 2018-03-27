### Analysis of Deep Learning Model, Random Forest Model and Manual Reviewers

**Notebook**: 
* [Model evaluation figures.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Model%20evaluation%20figures.ipynb) 

**Data**: 
* training_data.pkl from [data/file](https://github.com/griffithlab/manual_review_classifier/tree/master/data)
* sclc_batch_effect_correction.pkl from [data/file](https://github.com/griffithlab/manual_review_classifier/tree/master/random_forest/)
* sclc_batch_effect_correction_dropout.pkl from [data/file](https://github.com/griffithlab/manual_review_classifier/tree/master/data/deep_learning/)
* manual_reviewer_feature_rankings.txt from [data/file](https://github.com/griffithlab/manual_review_classifier/tree/master/data/)
* feature_import.pkl from [data/deep_learning/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/deep_learning/)
* feature_import.pkl from [data/random_forest/](https://github.com/griffithlab/manual_review_classifier/tree/master/data/random_forest/)

**Summary of Analysis**:
All three models generated from [Random forest.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Random%20forest.ipynb), [Deep learning model.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Deep%20learning%20model.ipynb), and [Logistic regression classifier.ipynb](https://github.com/griffithlab/manual_review_classifier/blob/master/notebooks/Logistic%20regression%20classifier.ipynb) were pulled into the notebook. AUC curves were plotted and parsed by call type. Reliability diagrams were plotted for the three models. Reliability diagrams for the deep learning model were also created parsed by call type. Finally, an example of the model performance (AUC and reliability) on hold out test set parsed by call type was performed.

The performance on the manual review validation set (new SCLC cases) was evaluated using data from `/data/deep_learning/sclc_batch_effect_correction_dropout.pkl` and `/data/random_forst/sclc_batch_effect_correction.pkl`