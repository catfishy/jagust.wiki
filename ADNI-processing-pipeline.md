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
The input to the -t flag is one of "adni", "dod", or "dep", depending on the source of the scans you want to organize. After calling the script, select the folder containing the downloaded *.xml files and subject folders, and the script will move them to the correct location. 

The main entry points for calling the pipeline are a series of shell scripts in `/home/jagust/ahorng/scripts/adni_preprocessing/`. You should run each sequentially, and wait until all the sge jobs have cleared from each step (looking at qstat) before running the next step. The scripts are listed below:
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

Make sure you've cloned this dataset on your local machine. All filepaths in the following section are relative to the root project directory, wherever that may be. Make sure to run python scripts from within the /python/ directory to make sure relative paths work, otherwise things may break.

### Downloading new files

Download ADNI and ADNIDOD study data from LONI, only keeping relevant files: *.csv files, no "Study Info", "Test Data" or "_Archive". Put ADNI documents in `/docs/ADNI/`, and DOD documents in `/docs/DOD/`.

Copy volumetric results from the cluster, which should be located at /home/jagust/ahorng/volumetric/. Put the latest ADNI volumetric results in `/docs/ADNI/` and the latest DOD volumetric results in `/docs/DOD/`.

Copy processing stream results from the cluster from /home/jagust/ahorng/preprocess_output/<latest_run_date> to local folder /output/preprocess_output/<latest_run_date>

Git commit to make sure new files don't disappear!

### Creating new LONI uploads

The script to do this is at `/python/aggregate_scan_means.py`. To update the script for a new run, you have to go into the main section of the script (under `if __name__ == '__main__':`) and make sure the file paths are pointing to the newest files. Specifically:

* change the `timestamp` variable to be the <latest_run_name> folder name, aka the date "mm-dd-yyyy".
* if we have new PVC output, make sure the PVC output files are updated under variables `adni_av1451_pvc_output`, `adni_av45_pvc_output`, `dod_av45_pvc_output`, and `dod_av1451_pvc_output`.

If you get a `No Date` error, then the registry and AV45META/TAUMETA files need to be updated. Successfully running this script should create new CSV outputs in `/output/<latest_run_date>`. For the most part, you're only concerned with the *regular* files (the *allregions* files only include freesurfer region values). The LONI_* files are meant for LONI upload.

### Creating new GIANT merged dataset

These scripts merge a ton of ADNI csv datasets together into one giant dataset:
* ADNI: `/python/master_parser.py`
* DOD: `/python/master_parser_dod.py`

Make sure to run them from within the `python` folder. Each script contains a lot of *syncing* functions, which are called in a specific order. Each *syncing* function calls an *import* function (which are all defined in `/python/utils.py`, which reads the corresponding CSV file and creates a parsed DataFrame for consumption. Then, the *syncing* function reads the DataFrame and merges the appropriate data into the giant CSV. All the input filepaths are defined in the main section at the bottom.

To create a new giant dataset, update the ```run_date``` variable to the newest run date (in mm-dd-yyyy form). Successfully running these scripts should create a new dataset in the root project directory.