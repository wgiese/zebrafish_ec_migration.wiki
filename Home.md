# Quantification of Endothelial Cell Migration

### Installation 

We recommend to create a conda environment or virtual environment via virtualenv (see https://virtualenv.pypa.io/). The analysis pipeline is based on kedro https://pypi.org/project/kedro/ version 0.16.6, which can be installed by

pip install kedro==0.16.6

Create project folder for, cloning this git repository into the, go the the on your system run

kedro install 

This will install all necessary packages in the environment.

### General steps of the pipeline

The pipeline assumes tracking data that is formatted according to the Cell Migration Standardisation Organisation (CMSO), see https://doi.org/10.1093/gigascience/giaa041. 

The main pipeline "trajectory_analysis_pipeline" contains the code to quantify the movement of endothelial cells in the zebrafish vessel network. 

![](https://github.com/wgiese/zebrafish_ec_migration/blob/master/docs/source/trajectory_alignment_fish_github.png)

### example pre-processing used in our paper (not covered in this pipeline)

* Step 1: *.sld to *.tiff conversion
* Step 2: motion correction (here by IMARIS)
* Step 3: segmentation of nuclei (here by IMARIS)
* Step 4: tracking of nuclei (here by IMARIS)
* Step 5: Conversion of tracking data ( from IMARIS) according to the CMSO standard (here exemplified for IMARIS) 

### Data availability

The tracking data will soon be available on Mendeley. 

Selection of embryos was performed using the following criteria: normal morphology, beating heart, presence of circulating red blood cells (in the case of MO-Gata1 visualization of formed lumens and heart beat-related expanding aorta). Live imaging movies in which embryos moved from the field of view (translational movement) were excluded from the analysis as not all time points could be followed.


