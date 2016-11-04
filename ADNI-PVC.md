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
The SGE* functions called by SGE via a Python wrapper (python wrapping code and qsub scripts are located at `/home/jagust/ahorng/scripts/pvc_sge`).

To create input for SGE, run `python /home/jagust/ahorng/scripts/pvc_sge/create_pvc_sge_input.py -t ['adni_av1451', 'adni_av45', 'dod_av45', 'dod_av1451']`. 

/home/jagust/ahorng/matlab/pvc/Rousset/groupings/