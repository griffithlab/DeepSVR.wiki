## Classify Data
`deepsvr classify_data --help`

### USAGE: 
**deepsvr classify_data [OPTIONS]**

| command  | full command  | type  |  description |
|---|---|---|---|
| -h  | --help  |   | Show this message and exit.  |
| -pdp  | --prepared-data-path  |  TEXT | Specify the 'train.pkl' file produced by the 'prepare_data' to perform inference on. Ignore the call.pkl used in training classifiers. |
| -mfp  | --model-file-path  | TEXT  | Specify the file path for the model json file. Created by the train_classifier command.  |
| -mwp  |  --model-weights-path | TEXT  | Specify the file path for the model weights file. Created by the train_classifier command.  |
| -pop  |  --predictions-out-path |  TEXT | Specify the file path for the predictions tab separated file.  |



### EXAMPLE: 
`deepsvr classify_data -pdp test/train.pkl -mfp model/deepsvr_model.json -mwp model/deepsvr_model_weights.h5 -pop predictions.tsv`


### OUTPUT: 
1) **predictions.tsv** - Tab separated file with output predictions for three labels (Somatic, Ambiguous, Fail), Maximum prediction, and Final Call.
