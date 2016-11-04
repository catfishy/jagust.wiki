This codebase provides a varied set of functions encompassing the standard processing pipelines for BACS MRI, AV1451 PET, AV45 PET, FDG PET, and Raclopride PET.

### Code Structure

The code is currently located at `/home/jagust/ahorng/scripts/lbl_preprocessing`. The code looks up its own location via the LBL_CODEPATH environment variable, so make sure that is set to the current location, and appended the the PYTHONPATH. 

* `file_utils.py`: 
* `mri_utils.py`: