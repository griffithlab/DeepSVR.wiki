To navigate this GitHub repo, it is necessary to install specific programs that ensure compatibility. Please follow the directions below to install the following:
1. Jupyter Notebook
1. Manual Review Environment
1. Initiate Jupyter Notebook

### Jupyter Install

Jupyter Notebooks is required to view the analysis in the `notebooks` directory. Methods for installing and accessing jupyter notebooks can be found at [http://jupyter.org/install](http://jupyter.org/install). We have copied the installation instructions here:

`python3 -m pip install --upgrade pip`

`python3 -m pip install jupyter`

### Manual Review Environment
Next, we will install the github repo and set up the conda environment. In your terminal, you must clone this github repo on your local drive and install the manual_review_classifier environment:

`git clone git@github.com:griffithlab/manual_review_classifier.git`

`cd manual_review_classifier`

`pip install -e .`

The dependencies of notebooks are:
* Tensorflow 1.1.0
* Keras 2.0.4
* Scikit-learn 0.18.1
* pandas 0.20.3
* numpy 1.12.1
* matplotlib 2.0.0
* seaborn 0.7.1

To create a conda environment using the meta.yaml file use the following:

<FIX THIS!!!!>
`conda env create -f mr_class`

### Initiate Jupyter Notebook
To navigate the repo, open your terminal, navigate to the manual_review_classifier repo, and initiate the manual_review_classifier environment using the following command: 

`source activate mr_class`


