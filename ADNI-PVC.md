# Running PVC for ADNI scans

### Folder Structure

The main folder for PVC output is located at `/home/jagust/ahorng/matlab/pvc/Rousset`, which also contains the MATLAB code which performs PVC. The Python code which wraps the PVC 

PVC itself is done in MATLAB, with these commands:
```
Run_Rousset.m
Apply_Rousset_PVC.m
SGE_Rousset_dod_av45.m
SGE_Rousset_dod_av1451.m
SGE_Rousset_adni_av45.m
SGE_Rousset_adni_av1451.m
```
The `SGE*.m` functions called by SGE via a Python wrapper. Python wrapping code and qsub scripts are located at `/home/jagust/ahorng/scripts/pvc_sge`.

### Specifying Rousset Groupings

The available groupings are in `/home/jagust/ahorng/matlab/pvc/Rousset/groupings/` as `*.mat` files. The name of the `*.mat` file is important - it refers to the "grouping name", which is used to refer to the grouping in other parts of the pipeline. At the time of writing, `aggregions.mat` is used for AV45, and `tauskullregions.mat` is used for AV1451. Keep in mind that `tauskullregions.mat` requires `aparc+aseg_withskull.nii`, which is created in steps 7+8 of the preprocessing pipeline.

To create a new grouping, see the script in this codebase located at `python/create_roi_groupings.py`. Make sure no regions are repeated in the grouping specification, and move the new file into `/home/jagust/ahorng/matlab/pvc/Rousset/groupings/` to prep for use.

### Running Rousset PVC

The scripts for refreshing PVC output in `/home/jagust/ahorng/scripts/pvc_sge`, as specified below:

* ADNI AV45:  `qsub_adni_av45.sh`
* ADNI AV1451: `qsub_adni_av1451.sh`
* ADNI DOD AV45: `qsub_dod_av45.sh`
* ADNI DOD AV1451: `qsub_dod_av1451.sh`



