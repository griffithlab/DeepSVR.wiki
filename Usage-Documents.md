## train_classifier

**deepsvr train_classifier [OPTIONS]**  

To view the usage documents execute the following command:  
`deepsvr train_classifier --help`  
<br>

| command  | full command  | type  |  description |
|---|---|---|---|
| -h  | --help  |   | Show this message and exit.  |
| -tfp  | --training-file-path  |  TEXT | Specify the pickle file produced by the 'prepare_data' command to be used to train a new classifier. |
| -lfp  | --label-file-path  | TEXT  | Specify the label (manual review call) pickle file produced by the 'prepare_data' command to be used to train a new classifier  |
| -mop  |  --model-out-file-path | TEXT  | Specify output file path for model json file(default:./deepsvr_model.json)  |
| -wop  |  --weights-out-file-path |  TEXT | Specify output file path for model weights file(default:data/deepsvr_model_weights.h5)  |


<br>
<br>

## prepare_data

**deepsvr prepare_data [OPTIONS]**

To view the usage documents execute the following command:  
`deepsvr prepare_data --help`
 <br>

| command  | full command  | type         |  description |
|----------|---------------|--------------|--------------|
| -h       | --help        |              | Show this message and exit.  |
|          | --header <br> --no-header  |   | Specify the pickle file produced by the 'prepare_data' command to be used to train a new classifier.    |
|          |  --skip_bam_readcount <br> --no-skip_bam_readcount |   | If bam readcount files already exist in output directory as a result of a prior run of the prepare_data command, skip the bam-readcount step  |
| -sfp     |  --samples-file-path | TEXT  | File path of tsv file with sample information. File should have the following columns in order: sample_name, tumor_bam_path, normal_bam_path, manual_review_file_path, reviewer, solid_tumor, reference_genome_fasta_file_path. If the reviewer is specified in the manual review file or not available for the dataset leave the column blank.The manual review file should have the following columns in order: chromosome, start, stop, reference, variant, call, tag, notes, reviewer. For the manual review file the reviewer column is optional. The solid tumor column should be 0 or 1, 0 denotes a blood based tumor and 1 a solid tumor. Labels need to match above. |
| -odp     |  --output-dir-path |  TEXT | Specify output directory: Readcount files and compressed pandas dataframe will be output here (default:~/training_data)  |

<br>
<br>


## classify_data

**deepsvr classify_data [OPTIONS]**

To view the usage documents execute the following command:  
`deepsvr classify_data --help`
 <br>

| command  | full command  | type  |  description |
|---|---|---|---|
| -h  | --help  |   | Show this message and exit.  |
| -pdp  | --prepared-data-path  |  TEXT | Specify the 'train.pkl' file produced by the 'prepare_data' to perform inference on. Ignore the call.pkl used in training classifiers. |
| -mfp  | --model-file-path  | TEXT  | Specify the file path for the model json file. Created by the train_classifier command.  |
| -mwp  |  --model-weights-path | TEXT  | Specify the file path for the model weights file. Created by the train_classifier command.  |
| -pop  |  --predictions-out-path |  TEXT | Specify the file path for the predictions tab separated file.  |
