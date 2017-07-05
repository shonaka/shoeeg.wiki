## Creating BEM head model for dipole fitting used later in EEGLAB
1. Use SPM12 to import multiple DICOM files to make it into one NIFTI (.nii) format file.
* http://www.fil.ion.ucl.ac.uk/spm/software/spm12/

2. Use BrainSuite to perform segmentation.
* http://neuroimage.usc.edu/brainstorm/Tutorials/SegBrainSuite

3. Once loaded into BrainStorm, manually locate coordinates (Nasion, Pre-auricular points, etc)
* http://neuroimage.usc.edu/brainstorm/CoordinateSystems

4. Right click the subject and create BEM surfaces
* Make sure there are no holes. If there's any, make sure to fill holes by right clicking and fill holes.

5. Click Functional Data tab in BrainStorm

6. Load Digitized channel locations

7. Warp the sensors to the BEM you created before by MRI registration -> Edit -> Project electrodes on surface

8. Then click on the loaded channel locations and then right click to compute head model

9. Export the Head model to MATLAB to save

## Doing source estimation in BrainStorm
1 - 5 is the same as above.

6. Load the processed EEG data from .set files created using EEGLAB

7. Delete the channels automatically imported and import the original channel file

8. Warp the channels to the MRI like 7. in "Creating BEM head model for ..."

9. Create noise covariance matrix (compute from the recorded data)

10. Create data covariance matrix (compute from the recorded data)

11. Compute the head model

12. Perform source estimation
