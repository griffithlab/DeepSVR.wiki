**Chapter 4.2 - Installation of deepsvr package**  
*Note: Please ensure that you are running these commands using python3 or greater.*

 The DeepSVR Package permits individuals to use the Deep Learning Classifier to perform automated somatic variant refinement. DeepSVR is being hosted in this GitHub repository and can be easily installed through BioConda channels. The instructions below describe how to download the repository and install DeepSVR.

### 1) Clone the DeepSVR GitHub Repo see [Repository - Installation](https://github.com/griffithlab/DeepSVR/wiki/Repository-Installation)
<br>

### 2) Install Anaconda see [Downloads - Anaconda](https://www.anaconda.com/download/)

Installing Anaconda requires first selecting an operating system for download. In our example, we have chosen to download Anaconda via Linux.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Anaconda_Installation_1.png)

After selecting the operating system you prefer, please download the Anaconda package using Python3.

![](https://github.com/griffithlab/DeepSVR/blob/master/wiki_figures/Anaconda_Installation_2.png)

You can test the Anaconda installation using the following command:
`conda --help`  
<br>

### 3) Add BioConda Channels

Once Anaconda has been installed. You must add the following channels to your conda environment:

`conda config --add channels defaults`  
`conda config --add channels conda-forge`  
`conda config --add channels bioconda`  
<br>

### 4) Install DeepSVR see [BioConda - DeepSVR](https://anaconda.org/bioconda/deepsvr)

Finally, once the environment is set-up, you can install the DeepSVR Package through the bioconda channel using the following command:  

`conda install deepsvr`

<br>

### 5) Test installation and view DeepSVR options
You can test the DeepSVR installation using the following command:

`deepsvr --help`  