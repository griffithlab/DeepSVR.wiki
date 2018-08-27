
## Chapter 4.1 - Tutorial Preface: 
<br>

Chapter 4 of this Wiki is a guide to using DeepSVR. While the classifier has many uses and can be tailored to your specific experimental and analytical needs, the subchapters of this Wiki are a detailed walkthrough to building the classifier using the original 41,000 variants described in the manuscript, followed by classification of variants on Chr22 of the breast cancer cell line tst1. The original 41,000 variants used to train the model are referred to as the Original Data, while the variants of tst1 are referred to as the Inference Data. 

To build the classifier using the Original Data and classify your own data, simply replace the tst1 Inference Data with your somatic variants. This tutorial is designed to facilitate a novice programmer using the deep learning model to classify their own putative somatic variants. Each subchapter walks through the necessary commands, their required inputs, and the generated output files.  

We strongly recommend creating the classifier with the Original 41,000 somatic variants because it is a large and diverse data set that equips the model with capabilities to handle many cancer types across solid and liquid tumors. We also recommend adding 5% (or >250) of your own manually reviewed variants to the training data in order to help mitigate batch effects. Upon reviewing the accuracy of the called variants via ROC curves, keep in mind that accuracy can be improved by increasing the amount of training data that you contribute. 
 
In following the tutorial, please reference the purple highlighted text boxes in the main figure to achieve context with what step you are currently performing.