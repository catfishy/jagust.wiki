This page describes the scripts for spatially normalizing PET scans to MNI 1mm space, then intensity normalizing by a reference region mask.

### Spatial Normalization

The MATLAB script which performs spatial normalization is `/home/jagust/ahorng/matlab/spatialnormalize.m`. By default, it normalizes an input scan into 1mm MNI space. 

The MATLAB script is called from the `spatialnormalize_subject` python function in `home/jagust/ahorng/scripts/adni/autorecon_adni.py`. That function is called via an SGE wrapper, which you can run by the following scripts:

* For DOD AV45: /home/jagust/ahorng/scripts/qsub_scripts/qsub-spatialnormalize-dod.sh
* For DOD AV45: /home/jagust/ahorng/scripts/qsub_scripts/qsub-spatialnormalize-dod-tau.sh
* For ADNI AV1451: /home/jagust/ahorng/scripts/qsub_scripts/qsub-spatialnormalize-tau.sh

Results can be found in the `/home/jagust/adni/*/snorm*` folders.

### Intensity Normalization

The intensity normalization script is `/home/jagust/ahorng/scripts/intensity_normalization.py`. The method used is to take the mean of the top 50% of voxels within the given mask, then divide the scan by that value. The script takes the following input parameters:

* `-i` : the input directory of spatially normalized results, e.g. /home/jagust/adni/adni_av1451/snorm_BL. The script looks for snorm* files within the input directory to intensity normalize
* `-t` : the type of reference region mask to use. In the script file, there is a global parameter called `MASKS`, which is a dictionary keyed by the possible mask names to input here, with values denoting the location of the mask. Keep in mind that the mask must be the same size/resolution as the spatially normalized input (can't use 2mm MNI masks on 1mm MNI PET)

Output files can be found within the input directory with the prefix `inorm_<mask_type>_snorm*`