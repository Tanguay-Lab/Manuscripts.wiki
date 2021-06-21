# The multi-dimensional embryonic zebrafish platform predicts flame retardant bioactivity

Lisa Truong<sup>1</sup>, Skylar Marvel<sup>2</sup>, David M Reif<sup>2</sup>, Dennis G Thomas<sup>3</sup>, Paritosh Pande<sup>3</sup>, Subham Dasgupta<sup>1</sup>, Michael T Simonich<sup>1</sup>, Katrina M Waters<sup>1,3</sup>, Robyn L Tanguay<sup>1</sup>
<br><br>
### Author affiliations:
  1. The Sinnhuber Aquatic Research Laboratory, Department of Environmental and Molecular Toxicology, and Environmental Health Sciences Center, Oregon State University, Corvallis, Oregon, USA
  2. Bioinformatics Research Center, Department of Biological Sciences, North Carolina State University, Raleigh, North Carolina, USA
  3. Biological Sciences Division, Pacific Northwest Laboratory, 902 Battelle Boulevard, P.O. Box 999, Richland, Washington 99352, USA

<br>

## Citation
Please cite the following if you use information or files from this repository:

<br>

>Truong L, Marvel S, Reif DM, Thomas D, Pande P, Dasgupta S, Simonich MT, Waters KM, and Tanguay RL. (2020). The multi-dimensional embryonic zebrafish platform predicts flame retardant bioactivity. *Reproductive Toxicology*. **96**: 359-369. doi:[10.1016/j.reprotox.2020.08.007](https://doi.org/10.1016/j.reprotox.2020.08.007).

<br>

PubMed ID: [32827657](https://pubmed.ncbi.nlm.nih.gov/32827657/)
<br>
PubMed Central ID: [PMC7892636](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7892636/)

<br>

## Abstract
Flame retardant chemicals (FRCs) commonly added to many consumer products present a human exposure burden associated with adverse health effects. Under pressure from consumers, FRC manufacturers have adopted some purportedly safer replacements for first-generation brominated diphenyl ethers (BDEs). In contrast, second and third-generation organophosphates and other alternative chemistries have limited bioactivity data available to estimate their hazard potential. In order to evaluate the toxicity of existing and potential replacement FRCs, we need efficient screening methods. We built a 61-FRC library in which we systemically assessed developmental toxicity and potential neurotoxicity effects in the embryonic zebrafish model. Data were compared to publicly available data generated in a battery of cell-based in vitro assays from ToxCast, Tox21, and other alternative models. Of the 61 FRCs, 19 of 45 that were tested in the ToxCast assays were bioactive in our zebrafish model. The zebrafish assays detected bioactivity for 10 of the 12 previously classified developmental neurotoxic FRCs. Developmental zebrafish were sufficiently sensitive at detecting FRC structure-bioactivity impacts that we were able to build a classification model using 13 physicochemical properties and 3 embryonic zebrafish assays that achieved a balanced accuracy of 91.7%. This work illustrates the power of a multi-dimensional *in vivo* platform to expand our ability to predict the hazard potential of new compounds based on structural relatedness, ultimately leading to reliable toxicity predictions based on chemical structure.

<br>

## Supplemental Files
### [Table S1 – Chemical Data and Raw Data for Figures 2 and 3](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Truong_et_al._(2020)_Reprod_Toxicol/Files/Supplemental_Table_1.xlsx)
* Table S1A - ChemProps and class – FRC properties, class, and sources for the 61 FRCs.
* Table S1B- LEL hit table – summary hit table used to generate the heatmap (expressed in uM)
* Table S1C- BMD – BMD values for each FRC and the 22 endpoints. 10000[SM1] indicates no bioactivity
* Table S1D - ToxCast Analysis – ToxCast data for the 45 FRCs
* Table S1E-Comparison of 12 FRCs – in vitro and in vivo LEC, POD or BMD values (log transformed)

### [Table S2 – Raw Zebrafish Data](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Truong_et_al._(2020)_Reprod_Toxicol/Files/Supplemental_Table_2.zip)
* my_key: 
  - chemical.ID - Tanguay Lab IDs used throughout
  - preferred_name – preferred name of FRC
  - casrn – cas number
  - pd_sample – EPA NCCT ID
  - gsid – EPA ID
* morph – developmental exposure raw morphology data 
* behav_24 – EPR raw data (bin every second)
* behav_5d – LPR raw data (bin every 6 seconds)

### [Table S3 – Model Input and Results](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Truong_et_al._(2020)_Reprod_Toxicol/Files/Supplemental_Table_3.xlsx)
* Table S3A - Model input (LEC) – The data matrix input into the model with LEC responses
* Table S3B - Model input (BMD) - The data matrix input into the model with BMD responses
* Table S3C -  MI (BMD, LEC) – The data matrix input into the model with BMD and LEC responses
* Table S3D -  MI phys chem – The data matrix input into the model with the 13 physico-chemical properties
* Table S3E - Model Output LEC – Summary Results, and model input for the training and test set using physical properties and LEC values
* Table S3F – MO Phys Chem - Summary Results, and model input for the training and test set using the 13 physico-chemical properties
* Table S3G – MO BMD (Morph, AUC) - Summary Results, and model input for the training and test set using physical properties and BMD values for morphology and AUC calculation for LPR
* Table S3H – MO BMD (Morph, MOV) - Summary Results, and model input for the training and test set using BMD values for morphology and MOV calculation for LPR
* Table S3I – MO BMD (all) - Summary Results, and model input for the training and test set using physical properties and BMD values for morphology and both LPR endpoints
* Table S3J – MO (all) - Summary Results, and model input for the training and test set using all endpoints 
* Table S3K – MO BMD (morph only) - Summary Results, and model input for the training and test set using physical properties and BMD for zebrafish morphology only

### [Table S4 – Data Dictionary](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Truong_et_al._(2020)_Reprod_Toxicol/Files/Supplemental_Table_4.xlsx)

### R Code and Related Files
* [SI1 – Noyes Hit Call Comparison R Script](https://github.com/Tanguay-Lab/Manuscripts/tree/main/Truong_et_al._(2020)_Reprod_Toxicol/Files/Hit_Comparison)
* [SI2 – Classification Model R script](https://github.com/Tanguay-Lab/Manuscripts/tree/main/Truong_et_al._(2020)_Reprod_Toxicol/Files/Classification_Model)

<br>

***

Copyright © 2020 Truong, Marvel, Reif, Thomas, Pande, Dasgupta, Simonich, Waters, and Tanguay. This is an open-access article distributed under the terms of the [Creative Commons Attribution License (CC BY-NC-ND)](https://creativecommons.org/licenses/by-nc-nd/4.0/).