![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Re-Train_Model_Header.jpg)

**Chapter 4.4 - Re-Training the Classifier**: In this module, we will describe the steps required to incorporate inference data into the Original Deep Learning Classifier to create an improved model. We will first give background on implications of incorporating your data into the machine learning model. We will then describe the input files that will be used to re-train the classifier. We also provide an example of how to incorporate the inference data into the original classifier. Finally, we will describe the output files from this exercise.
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

We have provided a tutorial for re-training a deep learning model using the original 41,832 variants described in the manuscript and the Tst1 Inference variants from previous chapter. To create this improved model, please follow the commands below:  

The first step is to concatenate the Inference Training File with the Original Training File.

* For the **INSERT OPTION NAME**, we recommend INSERT TEXT

Execute the following commands to make a new model directory:

```
INSERT CODE
``` 
<br>

### Output Files

Execution of these commands will result in INSERT outputs. The first is a INSERT TEXT

* INSERT NAME (INSERT WHERE IT IS)