## Create a Deep Learning Classifier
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


