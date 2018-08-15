![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Prepare_Data_Header.jpg)

**Chapter 4.3 - Prepare Data**: In this module we will describes the steps required to prepare exemplary inference data for deep learning model classification. We will first give background on data preparation for model assessment. We will then describe input files used to prepare inference data. We will provide an example of how to prepare inference data for classification and finally, we will describe the output files that will be used in subsequent chapters.
<br>

### Introduction to preparing your own data for classification

As mentioned in the previous chapter, we were unable to start from the raw data to build the machine learning model due to lack of space and compliance issues. However, it is possible to use deepsvr commands to turn **Raw Data** into **Prepared Data** to build your own classifier or prepare your data for classification using the model created in the previous chapter. In this module, we provide inference data, which allows us to understand how this step is completed on a smaller scale. The inference data is derived from a cell line (tst1) that has been condensed and is stored at .... 

<br>

### Input Files

* THING 1
* THING 2
* THING 3
* THING 4

#### Command Input 1: Indicate if Sample File has a Header

This part of the command (i.e., --header/--no-header) indicates if the sample file (i.e., the file in the -sfp command, see below) has a header or not. If this file has a header, use "--header". If the file does not have a header, use "--no-header".

#### Command Input 2: Indicate if Data Requires Running Bam Readcount

This part of the command (i.e., --skip_bam_readcount/--no-skip_bam_readcount) indicates if the output directory path (i.e., --output-directory-path, -od, see below) contains a `readcounts/` directory with completed readcounts for both the tumor and normal samples for all loci of interest. This will have been completed already if you have successfully run this command prior. If you have already successfully run bamreadcounts for these variants, use `--skip_bam_readcount`. If the file does not have a header, use `--no-skip_bam_readcount`.

#### Command Input 3: Path to Sample File

The Path to Sample File (i.e., --sample-file-path, -sfp) should direct the command to prepared data that will be used

#### Command Input 4: Path to Output Directory

The Path to Output Directory (i.e., --output-directory-path, -odp) should direct the command to prepared data that will be used


### Example

We have provided a tutorial for training a deep learning model using the 41,832 variants described in the manuscript. To create this model, please follow the commands below:  

* For the **Original Training File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Original Training File](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 
  
* For the **Original Call Files Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Original Call Files](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/create_classifier/) 

* For the **Path for Model / Weights Output**, we recommend making a `model/` directory in the `DeepSVR/deepsvr/tests/` directory.

Execute the following commands to make a new test directory:

`mkdir test/`  
  
`deepsvr prepare_data --header --no-skip_bam_readcount -sfp DeepSVR/deepsvr/tests/test_data/prepare_data/samples.tsv -odp test/`

### Output Files

* Directory with Normal Readcounts, Tumor Readcounts, and Sites Evaluated for Inference Data (Readcounts/)

* Inference Training Pickle (train.pkl)
 
* Inference Call Pickle (call.pkl)
