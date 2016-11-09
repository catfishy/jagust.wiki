The BACS processing pipeline code runs the BACS PET scans (of various tracers) through a series of common pre-processing steps. Many of the actual PET manipulation is does in MATLAB, called via python wrappers.

### Code Structure

The code is currently located at `/home/jagust/ahorng/scripts/lbl_preprocessing`. The code looks up its own location via the LBL_CODEPATH environment variable, so make sure that is set to the current location, and appended the the PYTHONPATH. Below are explanations of each python file:

* `file_utils.py`: subject logging, FS output validating, arda-public syncing, tgz unzipping, other file manipulation functions
* `mri_utils.py`: converting to nifti, running segment, coregistration, reslice
* `pet_utils.py`: finding frames, calculating DVR, converting to nifti, summing/averaging frames, realigning, coregistering, getting ROI means
* `freesurfer.py`: running freesurfer and coregistering outputs to baseline outputs.
* `pib.py`: PIB pipeline logic
* `fdg.py`: FDG pipeline logic
* `av1451.py`: AV1451 pipeline logic
* `rac.py`:  Raclopride pipeline logic

The `matlab` folder contains the MATLAB functions which are called through python. 

**Suzanne**: keep in mind that the function signatures in this folder probably differ from the original functions that you wrote; all are wrapped in try/catch to avoid zombie MATLAB processes, and some differ in input parameter format (see Calculate_Logan_DVR30to60_RAC_voxelwise.m, Calculate_Logan_DVR35to90_voxelwise.m, ConvertLBLPETdicoms_to_nii_timingfile.m, ConvertLBLPETecat_to_nii_timingfile.m). If you need to update the internal logic in these functions, just copy the internals over, not the whole file. 

The `bin` folder contains scripts which call various parts of the pipeline. The `qsub_scripts` subfolders contain the SGE wrappers for these scripts, so you should actually be using those. Only use the python scripts directly if you want to test run a single subject, in which case you can call as below:

* `python run_freesurfer.py -x <SUBJECT ID>`. By default, we skip Freesurfer reruns if a previous run has logged a fail. To override this, run with the option `-r`
* `python run_av1451_suvr.py -s <SUBJECT ID>`
* `python run_fdg_suvr.py -s <SUBJECT ID>`
* `python run_pib_dvr_suvr.py -s <SUBJECT ID>`
* `python run_rac.py -s <SUBJECT ID>`

