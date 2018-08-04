## Create a Deep Learning Classifier
`deepsvr classify_data --help`

### USAGE: deepsvr classify_data [OPTIONS]

| command  | full command  | type  |  description |
|---|---|---|---|
| -h  | --help  |   | Show this message and exit.  |
| -pdp  | --prepared-data-path  |  TEXT | Specify the 'train.pkl' file produced by the 'prepare_data' to perform inference on. Ignore the call.pkl used in training classifiers. |
| -mfp  | --model-file-path  | TEXT  | Specify the file path for the model json file. Created by the train_classifier command.  |
| -mwp  |  --model-weights-path | TEXT  | Specify the file path for the model weights file. Created by the train_classifier command.  |
| -pop  |  --predictions-out-path |  TEXT | Specify the file path for the predictions tab separated file.  |


### OUTPUT: 
This command will replace the `model.h5` and the `deep_learning_classifier.json` in the `/DeepSVR/data/` directory. 

### EXAMPLE: 
`createclassifier -tfp data/training_data.pkl`
* This example will re-recreate the deep_learning_classifier.json file and the model.h5 stored in `/DeepSVR/data/`
