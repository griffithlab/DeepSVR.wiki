## Create a Deep Learning Classifier

After DeepSVR has been successfully installed on your computer, the next step is to train a machine learning classifier that can be used to classify your own data. Creating a machine learning classifier takes three inputs:

* Prepared Data
* Manual Review Calls
* Path to Model Output File

### Input 1: Prepared Data

The prepared data should be a dataframe stored as a [Pickle Module](https://docs.python.org/2/library/pickle.html). Each row in the pickle file represents a single variant such that the length of the pickle file describes the total number of variants that will be used to train the model. For each variant, there should be 59 columns. Each column corresponds to a features associated with the variant. A description of these features can be found in [Supplementary Table 1](https://docs.google.com/spreadsheets/d/13AWc8zilijCb7TMBOLwaETfiK3OBECX4cGxAwEkGrDE/edit?usp=sharing)

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_1.jpg)


### Input 2: Manual Review Calls

Manual review calls should also be in a dataframe stored as a Pickle Module. Each row in the manual review calls pickle file should correspond to the row in the prepared data pickle file (i.e. index should  be equivalent). As a result, both files should have the same length. However, the manual review calls file should consist of only the index, which describes the variant, and a single column, which describes the manual review label associated with that variant. This column will provide the labels used by the machine learning model during model training.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_2.jpg)

### Input 3: Path to Model Output File


`deepsvr train_classifier --help`

### USAGE: 
**deepsvr classify_data [OPTIONS]**

| command  | full command  | type  |  description |
|---|---|---|---|
| -h  | --help  |   | Show this message and exit.  |
| -tfp  | --training-file-path  |  TEXT | Specify the pickle file produced by the 'prepare_data' command to be used to train a new classifier. |
| -lfp  | --label-file-path  | TEXT  | Specify the label (manual review call) pickle file produced by the 'prepare_data' command to be used to train a new classifier  |
| -mop  |  --model-out-file-path | TEXT  | Specify output file path for model json file(default:./deepsvr_model.json)  |
| -wop  |  --weights-out-file-path |  TEXT | Specify output file path for model weights file(default:data/deepsvr_model_weights.h5)  |


### INSTRUCTIONS: 

* For the **Training File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Training Data Pickle File](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 
  
* For the **Label File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Calls Pickle File](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 

### EXAMPLE: 
`mkdir model/`  

`deepsvr train_classifier -tfp DeepSVR/deepsvr/tests/test_data/create_classifier/training_data_features.pkl -lfp DeepSVR/deepsvr/tests/test_data/create_classifier/training_data_call.pkl -mop model/ -wop model/`

### OUTPUT:

1) **model/deepsvr_model.json** - Model stored as JSON

2) **model/deepsvr_model_weights.h5** - Stored weights for trained model


