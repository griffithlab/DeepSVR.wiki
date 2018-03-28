## Create a Deep Learning Classifier

The Deep Learning classifier presented in this manuscript has been stored as `model.h5` in the `/DeepSVR/data/` directory. This directory also contains the `deep_learning_classifier.json`, which  required to run the model. however, we have provided the ability to recreate the classifier using the `manual_review_classifier/data/training_data.pkl` file.

### USAGE:
python3 CreateClassifier.py \<training data path>
* \<training data path> = the training data path should point to a .pkl file that has the features desired for model development. In our example, we have 59 features (no reviewers, diseases collapse to solid vs. liquid).

### OUTPUT: 
This command will replace the `model.h5` and the `deep_learning_classifier.json` in the `/DeepSVR/data/` directory. 

### EXAMPLE: 
python3 CreateClassifier.py /data/training_data.pkl
* This example will re-recreate the deep_learning_classifier.json file and the model.h5 stored in `/DeepSVR/data/`
