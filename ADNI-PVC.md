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

The scripts for refreshing PVC output are in `/home/jagust/ahorng/scripts/pvc_sge`:

* ADNI AV45:  `qsub_adni_av45.sh`
* ADNI AV1451: `qsub_adni_av1451.sh`
* ADNI DOD AV45: `qsub_dod_av45.sh`
* ADNI DOD AV1451: `qsub_dod_av1451.sh`

The scripts determine which new PVC jobs need to be run, then runs + saves results into the appropriate subfolder of `/home/jagust/ahorng/matlab/pvc/Rousset`. Each qsub script sets a few environment variables, which downstream scripts read to determine PVC job parameters. None should be changed, except the following two:

* EMAIL=andyhorng@berkeley.edu (set to email of user)
* GROUPING='tauskullregions' (set to the "grouping name" to run)

### Aggregating results

PVC results from a run can be aggregated into one dataset with the script `/home/jagust/ahorng/matlab/pvc/Rousset/parse_results.py`. It takes the following input parameters:

* `-f`: the run output folder, e.g. `home/jagust/ahorng/matlab/pvc/Rousset/adni_av1451_output`
* `-g`: the grouping name, e.g. `tauskullregions`

If successfully completed, the script will generate a new dataset named <grouping name>.csv inside the output folder. Don't forget to copy new results locally into this code base for use in generating aggregate datasets! Within this repository, the pvc data reside in (relative to project root location):

* `pvc/pvc_adni_av1451`
* `pvc/pvc_adni_av45`
* `pvc/pvc_dod_av1451`
* `pvc/pvc_dod_av45`





