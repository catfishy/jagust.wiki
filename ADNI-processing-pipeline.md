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

Below are the steps to re-run the pipeline. Following these steps will refresh output for all combinations of ADNI/DOD, AV45/AV1451, TP/nonTP. Currently, the results are hard-wired to appear in `/home/jagust/ahorng/volumetric` and `/home/jagust/ahorng/preprocess_output/<run-date>`. That can be changed by changing the `OUTPUT_FOLDER` variable in `/home/jagust/ahorng/scripts/extract_aparc_aseg_stats.py`, and 

0a) Download new scans and organize into cluster scan repository
0b) Refresh subject list
1) Run TP freesurfer
2) Run TP coregistrations
3) Run NonTP freesurfer
4) Run NonTP coregistrations
5) Extract regional values
6) Aggregate results
7) *OPTIONAL* Run SPM segment 
8) *OPTIONAL* Add aparc with spm segment output regions)






## CSV Aggregation