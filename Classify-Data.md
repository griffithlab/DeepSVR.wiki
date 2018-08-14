## Classify Data
`deepsvr classify_data --help`

### USAGE: 
**deepsvr classify_data [OPTIONS]**




### EXAMPLE: 
`deepsvr classify_data -pdp test/train.pkl -mfp model/deepsvr_model.json -mwp model/deepsvr_model_weights.h5 -pop predictions.tsv`


### OUTPUT: 
1) **predictions.tsv** - Tab separated file with output predictions for three labels (Somatic, Ambiguous, Fail), Maximum prediction, and Final Call.
