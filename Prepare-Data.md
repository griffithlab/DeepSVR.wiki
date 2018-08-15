![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Prepare_Data_Header.jpg)

**Chapter 4.3 - Prepare Data**: In this module we will describes the steps required to prepare exemplary inference data for deep learning model classification. We will first give background on the prepare data commend for classifier development and model assessment. We will then describe input files used to prepare inference data. We will provide an example of how to prepare inference data for classification and finally, we will describe the output files that will be used in subsequent chapters.
<br>

### Introduction to preparing your own data for classification

As mentioned in the previous chapter, we were unable to start from the raw data to build the machine learning model due to lack of space and compliance issues. However, it is possible to use deepsvr commands to turn **Raw Data** into **Prepared Data** to build your own classifier. This requires use of the `deepsvr prepare_data` command. This command takes 3 inputs: tumor/sequencing data (i.e., BAM files), reference genome, and manual review labels. The outputs are two pickle dataframes that are formatted for classifier development and or variant classification. This output served as the input for Chapter 4.2. In this module, we will demonstrate how to use the `deepsvr prepare_data` command. The command will be used to prepare inference data for subsequent classification using the model created in Chapter 4.2. The inference data is derived from a breast cancer cell line called tst1. To enable storage on the GitHub repo, we have limited the inference data to variants called on Chr22. In the `DeepSVR/deepsvr/tests/test_data/prepare_data/` directory, we provide the Chr22 FASTA file, the condensed BAM files for tst1 (normal and tumor), locations for variants that require classification, and manual review labels for these selected variants.
<br>

### Input Files

* Verify if Header is Present on Samples File
* Verify if BamReadcounts is Required for Tumor/Normal BAM Files
* Path to Sample File
* Path to Output Directory

#### Command Input 1: Indicate if Sample File has a Header

This part of the command (i.e., --header/--no-header) indicates if the sample file (i.e., the file used as the -sfp input, see below) has a header or not. If this file has a header, use "--header". If the file does not have a header, use "--no-header".

#### Command Input 2: Indicate if BAM files Require BamReadcounts

[BamReadcounts](https://github.com/genome/bam-readcount) is a package created by individuals at the McDonnell Genome Institute to determine sequencing features associated with a particular loci for individual samples. Running BamReadcounts will pull features used by the model for variant classification. The input for BamReadcounts is the aligned BAM files for both the tumor and normal samples and a list of coordinates that require feature analysis. The output of the BamReadcounts is a `readcounts/` directory that contains coordinate information. Given that BamReadcounts can take a long time to run, we have provided the option to skip BamReadcounts if you have already successfully run this command prior. Therefore, This option (--skip_bam_readcount/--no-skip_bam_readcount) allows you to indicate if the output directory path (i.e., --output-directory-path, -od, see below) contains a `readcounts/` directory with completed BamReadcounts for both the tumor and normal samples for all loci of interest. If you have already successfully run bamreadcounts for these variants, use `--skip_bam_readcount`. If the file does not have a header, use `--no-skip_bam_readcount`.

#### Command Input 3: Path to Sample File

The Path to Sample File (i.e., --sample-file-path, -sfp) should be a path that directs the command to files required to prepare the data. We have provided an example of the sample file format below:

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Prepare_Data_2.jpg)

If a header is present, it should list the "sample_name", "tumor_bam", "normal_bam", "reviewer", "solid_tumor", and "reference_fasta_file_path". In this example, we only have one sample, which is the tst1 breast cancer cell line. If needed, you can add rows for different samples. When executing the prepare data command, the function will iterate through each sample sequentially and append to final output files. The input for tumor_bam and the normal_bam columns are paths to each of these files. The input for the manual_review column is the path to the manual review file. An example of the manual review file has been provided. Specifically, the manual review file requires six columns ("Chromosome", "Start", "Stop", "Reference", "Variant", "Call"). For more information about conducting manual review and creating output files for this step, please refer to our [Manual Review Standard Operating Procedure](https://www.biorxiv.org/content/early/2018/02/21/266262). The reviewer column is optional and is used to assess reviewer performance and change in model metrics as a response to different reviewers. The final column is the path to the reference FASTA file, which should correlate with the file used to align the tumor_bam and normal_bam.

#### Command Input 4: Path to Output Directory

The Path to Output Directory (i.e., --output-directory-path, -odp) should be a path that directs the command to where the two outputs will be stored. These outputs will be called in subsequent commands to classify your own data.


### Example

We have provided a tutorial for preparing Inference Pickle Files that can be used for variant classification. To prepare data for tst1, please follow the commands below:  

* For the **Sample File Path**, we recommend using the data provided in the DeepSVR GitHub Repository: [Inference Raw Data](https://github.com/griffithlab/DeepSVR/tree/master/deepsvr/tests/test_data/prepare_data) 
  
* For the **Output Directory Path**, we recommend making a `test/` directory in the `DeepSVR/deepsvr/tests/` directory.

Execute the following commands to make a new test directory:

```
mkdir test/
```
  
```
deepsvr prepare_data --header --no-skip_bam_readcount -sfp DeepSVR/deepsvr/tests/test_data/prepare_data/samples.tsv -odp test/
```

### Output Files

* Directory with Normal Readcounts, Tumor Readcounts, and Sites Evaluated for Inference Data (Readcounts/)

* Inference Training Pickle (train.pkl)
 
* Inference Call Pickle (call.pkl)
