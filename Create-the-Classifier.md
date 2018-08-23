![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_Header.jpg)

**Chapter 4.3 - Creating the Classifier**: In this module, we will describe the steps required to create the Deep Learning Classifier using the original data described in the manuscript. We will first give background on building a deep learning model to automate somatic variant refinement. This includes describing the features and labels that are important for this module. We will then describe the input files that will be used to create the classifier. We also provide an example of how to build the deep learning model using data derived from this GitHub. Finally, we will describe the output files that will be used to classify your data in subsequent chapters.
<br>

### Introduction to the Deep Learning Classifier

Currently, in the massively parallel sequencing pipeline, somatic variant refinement is often required to filter out false positives derived from automated somatic variant callers. In this chapter, we will demonstrate a method to build a machine learning model that can automate somatic variant refinement, as described in the manuscript. Building an automated method for somatic variant refinement requires assembling a large amount of specific sequencing data that is important for training the model. Specifically, the model requires aligned BAM files, tumor data (e.g., tumor type), which are converted into a standardized dataframe of 59 features for each variant. The model also requires gold-standard labels to train the model, which in this case are manual review calls.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_3.jpg)


To date, we have collected over 41,000 variants with both sequencing data and manual review labels. While many of these data have been made publicly available, there are a variety of reason prohibiting us from starting with the raw sequencing data for classifier development. First, data required to develop the machine learning model are derived from ~900 BAM files, which is too large to store on public servers or locally. Second, many of the samples used in this analysis are not available due to either lack of publication or HIPAA reasons. Finally, until recently, manual review of variants derived from automated somatic variant callers was not standardized, therefore, the manual review files contain variant calls that are not compatible with our classifier.

Given these limitations, we have condensed the large inputs into pre-prepared data files that allow us to create the classifier. These prepared data files will be described in detail below.
<br>

### Input Files

* Path to Original Training File
* Path to Original Call File
* Path for Model / Weights Output

#### Command Input 1: Path to Original Training File

The Path to Original Training File (i.e., --training-file-path, -tfp) should direct the command to prepared data that will be used to train the model. These prepared data should be a dataframe stored as a [Pickle Module](https://docs.python.org/2/library/pickle.html). Each row in the pickle file represents a single variant such that the length of the pickle file describes the total number of variants that will be used to train the model. For each variant, there should be 59 columns. Each column corresponds to a features associated with the variant. A description of these features can be found in [Supplementary Table 1](https://docs.google.com/spreadsheets/d/13AWc8zilijCb7TMBOLwaETfiK3OBECX4cGxAwEkGrDE/edit?usp=sharing)

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_1.jpg)


#### Command Input 2: Path to Original Call Files

The Path to Original Call Files (i.e., --label-file-path, -lfp) should be a path that directs the command to manual review labels associated with the variants used to train the model. These manual review labels should also be in a dataframe stored as a Pickle Module. Each row in the original call file should correspond to the row in the prepared data pickle file (i.e., index should  be equivalent). As a result, both files should have the same length. However, the original call file should consist of only the index, which describes the variant, and a single column, which describes the manual review label associated with that variant. This column will provide the labels used by the machine learning model during model training.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Create_Classifier_2.jpg)

#### Command Input 3: Path for Model / Weights Output

The Path for Model / Weights Output (i.e., --model-out-file-path, -mop; and --weights-out-file-path, -wop) should be a path that directs the command to where the two outputs will be stored. The file names designated in this option will be the ultimates names of the files. In this example, we have chosen to call the model, "deepsvr_model.json" and the weights, "deepsvr_model_weights.h5". These outputs will be called in subsequent commands to classify your own data.
<br>

### Example  

We have provided a tutorial for training a deep learning model using the 41,832 variants described in the manuscript. To create this model, please follow the commands below:  

* For the **Original Training File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Original Training File](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 
  
* For the **Original Call Files Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Original Call Files](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 

* For the **Path for Model / Weights Output**, we recommend making an `original_model/` directory in the `DeepSVR/deepsvr/tests/` directory.

Execute the following commands to make a new model directory:

```
cd DeepSVR/deepsvr/tests/ 

mkdir original_model/
``` 

Next, we can train the classifier using the training_data_features.pkl and the training_data_call.pkl labels. The output from this command will be stored in the model/ directory:  

```
deepsvr train_classifier -tfp test_data/create_classifier/training_data_features.pkl -lfp test_data/create_classifier/training_data_call.pkl -mop original_model/deepsvr_model.json -wop original_model/deepsvr_model_weights.h5
```
<br>

### Output Files

Execution of these commands will result in two outputs. The first is a [JavaScript Object Notation File](https://en.wikipedia.org/wiki/JSON) (.json), which stores model characteristics. The second is a [Hierarchical Data Format File](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) (.h5), which stores classifier weights. The model output file path is a path to the place where you want to store these files.

* JSON Model (original_model/deepsvr_model.json)
* Model Weights (original_model/deepsvr_model_weights.h5)