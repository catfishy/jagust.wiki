# Setting up cluster environment variables

### Set up bash environment
Add the following lines to your ~/.bashrc:
```
export LBL_CODEPATH=/home/jagust/ahorng/scripts/lbl_preprocessing
export PYTHONPATH=${PYTHONPATH}:${LBL_CODEPATH}

export ALL_TP="BL Scan2 Scan3 Scan4 Scan5"
export PREPROC_OUTPUT="/home/jagust/ahorng/preprocess_output"
export VOLUME_OUTPUT="/home/jagust/ahorng/volumetric"
export TEMP_FOLDER="/home/jagust/ahorng/temp"

export EMAIL=andyhorng@berkeley.edu

export FREESURFER_HOME=/usr/local/freesurfer_x86_64-5.3.0
export SUBJECTS_DIR=/home/jagust/adni/adni_av45/freesurfer/
source $FREESURFER_HOME/SetUpFreeSurfer.sh

export JAVA_HOME=/usr/lib/jvm/java/
export RSTUDIO_WHICH_R=/usr/bin/R
alias R="/usr/bin/R"
alias Rscript="/usr/bin/Rscript"
```
Change the EMAIL to your email, and the PREPROC_OUTPUT and TEMP_FOLDER to the desired locations. Then run
```source ~/.bashrc```

### Set up MATLAB paths
Add this line:
```
addpath(genpath('/home/jagust/ahorng/matlab'))
```
to your ~/matlab/startup.m file
