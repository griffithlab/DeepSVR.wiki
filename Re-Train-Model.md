![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Re-Train_Model_Header.jpg)

**Chapter 4.6 - Re-Training the Classifier**: In this module, we will describe the steps required to incorporate inference data into the Original Deep Learning Classifier to create an improved model. We will first give background on implications of incorporating your data into the machine learning model. We will then describe the input files that will be used to re-train the classifier. We also provide an example of how to incorporate the inference data into the original classifier. Finally, we will describe the output files from this exercise.
<br>

### Introduction to Re-Training the Deep Learning Model

Despite the fact that the Original Model was created using an incredibly diverse dataset, we recognize that use on external data might show reduced performance due to batch effects associated with new data. Therefore, we have provided ways to incorporate your own data into the Original Raw Data and Re-Train the model to improve performance on new data sets. This module will describe a method to incorporate this new data into the classifier for re-training.

As mentioned in the manuscript, we recommend performing manual review on approximately 5% of your data and/or >250 variants for re-training the model. It is also recommended that the manual review follows the [Standard Operating Procedure](https://www.biorxiv.org/content/early/2018/02/21/266262) described by Barnell et. al.

<br>

### Input Files

* Path to Inference/Original Training File
* Path to Inference/Original Call File
* Path for Model / Weights Output

<br>

### Example  

We have provided a tutorial for re-training a deep learning model using the original 41,832 variants described in the manuscript and the Tst1 Inference variants from the previous chapter. To create this improved model, please follow the commands below:  

The first step is to concatenate the Inference Training File with the Original Training File. First ensure that you are in the `DeepSVR/deepsvr/tests/` directory. We recommend creating a new directory for the augmented prepared data files:

`mkdir augmented_training_data`

Once you have created this new directory, you can access python with the following command:

`python3`

If this was successful, you will see ">>>" in the command line. Once you have accessed python, use the following command to concatenate the Inference Training Files with the Original Training Files:

```
import pandas as pd

pd.concat([pd.read_pickle('test_data/create_classifier/training_data_features.pkl'), pd.read_pickle('inference/train.pkl')]).to_pickle('augmented_training_data/augmented_train.pkl')

pd.concat([pd.read_pickle('test_data/create_classifier/training_data_call.pkl'), pd.read_pickle('inference/call.pkl')]).to_pickle('augmented_training_data/augmented_call.pkl')
```

To exit python, hold down control and type "d".

If you look into the augmented_training_data_folder, you will now see two new files called "augmented_call.pkl" and "augmented_train.pkl"

The next step is to create a new classifier using the augmented data. We recommend creating a new directory in the `DeepSVR/deepsvr/tests/` directory to hold the new model:

`mkdir augmented_model`

We will now use the `deepsvr create_classifier` command to make a new model using the augmented data:

```
deepsvr train_classifier -tfp augmented_training_data/augmented_train.pkl -lfp augmented_training_data/augmented_call.pkl -mop augmented_model/deepsvr_model.json -wop augmented_model/deepsvr_model_weights.h5
```

We will then use the `deepsvr classify_data` to reassess model performance with inclusion of the new tst1 data:

```deepsvr classify_data -pdp inference/train.pkl -mfp augmented_model/deepsvr_model.json -mwp augmented_model/deepsvr_model_weights.h5 -pop augmented_predictions.tsv```

Finally, you can assess the improved performance by using the [Analyze Predictions.ipynb Jupyter Notebook](https://github.com/griffithlab/DeepSVR/blob/master/deepsvr/tests/test_data/Analyze%20Predictions.ipynb). Instructions for this process can be found in the [Classify Data Sub-Chapter](https://github.com/griffithlab/DeepSVR/wiki/Classify-Data).
