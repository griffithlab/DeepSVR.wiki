![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Classify_Data_Header.jpg)

**Chapter 4.5 - Classify Data**: In this module, we will describe the steps required to classify Inference variants using the Original Classifier. We will first give background on automated somatic variant refinement. This includes describing somatic variant refinement using manual review. We will then describe the input files that will be used to classify inference variants and provide an example of how to run the command. Finally, we will describe the output files and how to analyze them for accuracy.
<br>

### Introduction to the Classifying Variants

Variant classification is set to emulate somatic variant refinement via manual review. As mentioned, our group has published a [Manual Review Standard Operating Procedure (SOP)](https://www.biorxiv.org/content/early/2018/02/21/266262) to standardize somatic variant refinement. We used this SOP to create the labels for training the classifier and output labels reflect the three calls used during manual review (Somatic, Ambiguous, Fail).* In this module, we will use the original classifier to predict calls for inference variants. We will then assess the accuracy of these calls compared to manual review labels provided by individuals who performed manual review on the inference data. Given that accuracy depends on correct gold-standard manual review lables, we recommend that individuals using this tool are familiar with the manual review SOP.

*_Note: Germline Calls were merged into one fail class_
<br>

### Input Files

* Path to Prepared Data
* Path to Model / Weights Files
* Path for Predictions Output

#### Command Input 1: Path to Prepared Data

The Path to Prepared Data (i.e., --prepared-data-path, -pdp) should be a path that directs the command to where the training pickle files is stored. This training pickle file was created in Chapter 4.4 when we Prepared Inference Data.

#### Command Input 2: Path to Model / Weights Files

The Path for Model / Weights Files (i.e., --model-file-path, -mfp; and --model-weights-path, -mwp) should be a path that directs the command to where the model and weights are stored. This path was created in Chapter 4.3 when we Created the Original Model using original prepared pickle files.

#### Command Input 3: Path for Predictions Output

The Path for Predictions Output (i.e., --predictions-out-path, -pop) should be a path that directs the command to where the prediction output will be stored.
<br>


### Example  

We have provided a tutorial for classifying variants using the variants on Chr22 of the tst1 breast cancer cell line. To classify these variants, use the command below:  

```
deepsvr classify_data -pdp inference/train.pkl -mfp original_model/deepsvr_model.json -mwp original_model/deepsvr_model_weights.h5 -pop predictions.tsv
```

### Output Files

Execution of these commands will result in one output. This output is a tab-delimitated predictions file:

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Classify_Data_1.jpg)

Each row in the output file represents a variant whereby the index indicates the variant being classified. For each variant, the first three columns are predictions for the three types of calls (Ambiguous, Fail, Somatic), and the fourth column is the maximum prediction for all three calls. The final column is the final label (A=Ambiguous, F=Fail, S=Somatic) determined by the model.

* Tab-separated Predictions File (predictions.tsv)
<br>

### Accuracy Assessment

To assess accuracy of the predictions from the classifier, we can use the [Analyze Predictions.ipynb Jupyter Notebook](https://github.com/griffithlab/DeepSVR/blob/master/deepsvr/tests/test_data/Analyze%20Predictions.ipynb). To access this notebook open a terminal and execute the following commands:

```
cd test_data/
jupyter notebook
```
The terminal should open a browser and indicate the URL that can be used to visualize in the browser:

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Classify_Data_2.jpg)

Open the provided Jupyter Notebook entitled "Analyze Predictions.ipynb":

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Classify_Data_3.jpg)

After opening the "Analyze Predictions.ipynb", you will be prompted to designate the input files for analysis. This requires inputting a prediction file and inputting a call file. If you have been following the tutorial thus far, the path to the predictions input will be, '../predictions.tsv' and the path to the calls pickle file will be, '../test/call.pkl'. We have provided screen shots of the initial notebook upon opening and the required format for analysis:

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Classify_Data_4.jpg)

Once the inputs have been updated in the Jupyter Notebook, click the "Kernal" option and select, "Restart & Run All". This will produce a ROC curve, Reliability Diagrams, and Output Distributions for your predictions when compared to the original manual review calls.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Classify_Data_5.jpg)


Tips for understanding your outputted ROC curve can be found using the [SciKit - Python Machine learning module] (http://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_curve.html).
