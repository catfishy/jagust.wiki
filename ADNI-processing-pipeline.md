# Introduction

The ADNI pipeline consists of two parts:
- [Preprocessing](#pet-processing) of AV45/AV1451 PET and extraction of regional values
- [Aggregating](#csv-aggregation) multiple ADNI CSV files together into one giant dataset

## PET Processing

Processing the PET scans happens entirely on the cluster, heavily relying on SGE. There is one project folder for each PET tracer x ADNI dataset, located at:

ADNI AV45: ```/home/jagust/adni/adni_av45```

ADNI AV1451: ```/home/jagust/adni/adni_av1451```

ADNI DOD AV45: ```/home/jagust/adni/dod_adni```

ADNI DOD AV1451: ```/home/jagust/adni/dod_adni_av1451```

ADNI DEP AV45: ```/home/jagust/adni/dep_adni_av45```

ADNI DEP AV1451: ```/home/jagust/adni/dep_adni_av1451```

Each project folder is setup in an identical directory structure. Each contains the following folders for timepoint-specific analyses (PET coregistrations to the closest MRI):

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
And the following for non-timepoint specific analyses (PET coregistrations to the baseline MRI):
```
freesurfer_nontp
rcorg_nontp_BL
rcorg_nontp_Scan2
rcorg_nontp_Scan3
snorm_nontp_BL
snorm_nontp_Scan2
snorm_nontp_Scan3
```




## CSV Aggregation