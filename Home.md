# Quantification of Endothelial Cell Migration

### pre-processing (not covered in this pipeline)

* Step 1: *.sld to *.tiff conversion
* Step 2: motion correction (here by IMARIS)
* Step 3: segmentation of nuclei (here by IMARIS)
* Step 4: tracking of nuclei (here by IMARIS)
* Step 5: Conversion of tracking data ( from IMARIS) according to the CMSO standard (here exemplified for IMARIS)

### installation 

Create a virtual environment via https://virtualenv.pypa.io/en/stable/ or conda. The analysis pipeline is based on kedro https://pypi.org/project/kedro/ version 0.16.6 , which can be installed by

pip install kedro==0.16.6

After cloning this git repository on your system run

kedro install 

This will install all necessary packages in the environment.

## General steps of the pipeline
 

