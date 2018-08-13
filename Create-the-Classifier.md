## Create a Deep Learning Classifier

After DeepSVR has been successfully installed on your computer, the next step is to train a machine learning classifier that can be used to classify your own data. Creating a machine learning classifier takes three inputs:

* Training File Path
* Label File Path
* Model Output File Path / Weights Output File Path

### Input 1: Training File Path

The Training File Path should direct the command to data that is used to train the model. These prepared data should be a dataframe stored as a [Pickle Module](https://docs.python.org/2/library/pickle.html). Each row in the pickle file represents a single variant such that the length of the pickle file describes the total number of variants that will be used to train the model. For each variant, there should be 59 columns. Each column corresponds to a features associated with the variant. A description of these features can be found in [Supplementary Table 1](https://docs.google.com/spreadsheets/d/13AWc8zilijCb7TMBOLwaETfiK3OBECX4cGxAwEkGrDE/edit?usp=sharing)

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_1.jpg)


### Input 2: Label File Path

The Label File Path should be a path that directs the command to manual review labels associated with the variants used to train the model. These manual review labels should also be in a dataframe stored as a Pickle Module. Each row in the manual review calls pickle file should correspond to the row in the prepared data pickle file (i.e. index should  be equivalent). As a result, both files should have the same length. However, the manual review calls file should consist of only the index, which describes the variant, and a single column, which describes the manual review label associated with that variant. This column will provide the labels used by the machine learning model during model training.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_2.jpg)

### Input 3: Model Output File Path / Weights Output File Path

Execution of this command will result in two outputs. The first is a [JavaScript Object Notation File](https://en.wikipedia.org/wiki/JSON) (.json), which stores model characteristics. The second is a [Hierarchical Data Format File](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) (.h5), which stores classifier weights. The model output file path is a path to the place where you want to store these files.

`deepsvr train_classifier --help`

### Usage: 
**deepsvr classify_data [OPTIONS]**

| command  | full command  | type  |  description |
|---|---|---|---|
| -h  | --help  |   | Show this message and exit.  |
| -tfp  | --training-file-path  |  TEXT | Specify the pickle file produced by the 'prepare_data' command to be used to train a new classifier. |
| -lfp  | --label-file-path  | TEXT  | Specify the label (manual review call) pickle file produced by the 'prepare_data' command to be used to train a new classifier  |
| -mop  |  --model-out-file-path | TEXT  | Specify output file path for model json file(default:./deepsvr_model.json)  |
| -wop  |  --weights-out-file-path |  TEXT | Specify output file path for model weights file(default:data/deepsvr_model_weights.h5)  |


### Example: 

* For the **Training File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Training Data Pickle File](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 
  
* For the **Label File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Calls Pickle File](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 

### EXAMPLE: 
`mkdir model/`  

`deepsvr train_classifier -tfp DeepSVR/deepsvr/tests/test_data/create_classifier/training_data_features.pkl -lfp DeepSVR/deepsvr/tests/test_data/create_classifier/training_data_call.pkl -mop model/ -wop model/`

### OUTPUT:

1) **model/deepsvr_model.json** - Model stored as JSON

2) **model/deepsvr_model_weights.h5** - Stored weights for trained model


