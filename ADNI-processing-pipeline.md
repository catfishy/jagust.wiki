# Introduction

The ADNI pipeline consists of two parts:
- [Preprocessing](#pet-processing) of AV45/AV1451 PET and extraction of regional values
- [Aggregating](#csv-aggregation) multiple ADNI CSV files together into one giant dataset

## PET Processing

### Directory setup

Processing the PET scans happens on the cluster, heavily relying on SGE. There is one project folder for each PET tracer x ADNI dataset, located at:

ADNI AV45: ```/home/jagust/adni/adni_av45```

ADNI AV1451: ```/home/jagust/adni/adni_av1451```

ADNI DOD AV45: ```/home/jagust/adni/dod_adni```

ADNI DOD AV1451: ```/home/jagust/adni/dod_adni_av1451```

ADNI DEP AV45: ```/home/jagust/adni/dep_adni_av45```

ADNI DEP AV1451: ```/home/jagust/adni/dep_adni_av1451```

Each project folder is setup in an identical directory structure. Each contain the following folders for timepoint-specific analyses ("TP", PET coregistrations to the closest MRI):

```
freesurfer_BL
freesurfer_Scan2
freesurfer_Scan3
rcorg_BL
rcorg_Scan2
rcorc_Scan3
snorm_BL
snorm_Scan2
snorm_Scan3
```
And the following for non-timepoint specific analyses ("nonTP", PET coregistrations to the baseline MRI):
```
freesurfer_nontp
rcorg_nontp_BL
rcorg_nontp_Scan2
rcorg_nontp_Scan3
snorm_nontp_BL
snorm_nontp_Scan2
snorm_nontp_Scan3
```
The freesurfer* folders contain freesurfer output (there is a meta.csv file within each subject folder which specifies the MRIs that were used as input). To avoid duplicate work, non-timepoint-specific Freesurfer output is softlinked from the timepoint-specific output whenever possible. The rcorg* folders contain MRI-coregistered PET scans, and the snorm* folders contain spatially normalized PET scans.

Below are the steps to re-run the pipeline. Following these steps will refresh output for all combinations of ADNI/DOD, AV45/AV1451, TP/nonTP. Currently, the results are hard-wired to appear in `/home/jagust/ahorng/volumetric` and `/home/jagust/ahorng/preprocess_output/<run-date>`. That can be changed by changing the `OUTPUT_FOLDER` variable in `/home/jagust/ahorng/scripts/extract_aparc_aseg_stats.py`, and the `PREPROC_OUTPUT` and `TEMP_FOLDER` bash environment variables.

### Code structure

Before running the pipeline, download any new MRI and PET scans, and organize them into the appropriate subject folder & scan repository. To do this, download scans from LONI, then call 
```python /home/jagust/ahorng/scripts/organize_data_andy.py -t <adni/dod/dep>```
The input to the -t flag is one of "adni", "dod", or "dep", depending on the source of the scans you want to organize. After calling the script, select the location of the downloaded *.xml files and subject folders, and the script will move them to the correct location. 

The main entry points for calling the pipeline are a series of shell scripts in `/home/jagust/ahorng/scripts/qsub_scripts/`. You should run each sequentially, and wait until all the sge jobs have cleared from each step (looking at qstat) before running the next step. The scripts are listed below:
```
0) Step0_refresh_subjects.sh : Refresh subject list
1) Step1_TP_freesurfer.sh : Run TP freesurfer
2) Step2_TP_coregister.sh : Run TP coregistrations
3) Step3_NonTP_freesurfer.sh : Softlink TP FS results if possible, and run NonTP freesurfer
4) Step4_NonTP_coregister.sh : Remove unecessary FS result folders, Run NonTP coregistrations
5) Step5_whitemask_extract.sh : Create white matter mask, calculate volumetric stats, extract regional PET values
6) Step6_aggregate_results.sh : Aggregate results
7) *OPTIONAL* Step7_spm_segment.sh : Run SPM segment on FS results
8) *OPTIONAL* Step8_postprocess.sh : Add aparc with spm segment output regions (for use in PVC)
```
A lot of the python code underlying these scripts is located in `/home/jagust/ahorng/scripts/adni/autorecon_adni.py`. The qsub scripts are located in `/home/jagust/ahorng/scripts/qsub_scripts/`. The matlab code is located in `/home/jagust/ahorng/matlab/`




## CSV Aggregation