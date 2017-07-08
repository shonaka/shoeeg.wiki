## Creating BEM head model for BrainStorm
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

8. Load the processed EEG data from .set files created using EEGLAB

9. Delete the channels automatically imported and import the original channel file

10. Create noise covariance matrix (compute from the recorded data)

11. Create data covariance matrix (compute from the recorded data)

12. Compute the head model

13. Perform source estimation


## Creating a BEM head model for EEGLAB dipfit

1. The same as above, process MRI first.

2. Based on the tutorial from the [fieldtrip toolbox](http://www.fieldtriptoolbox.org/tutorial/headmodel_eeg_bem) create BEM head model for each subject.

3. Try using 'dipoli' or 'bemcp' as an option.

4. Make sure to create a new field in 'vol.bnd' called 'vol.bnd.pnt' which is copied from 'vol.bnd.pos' in the same field. (Somehow '.pnt4' is not recognized properly when dipole fitting in the EEGLAB).

5. Use class_DIPFIT.m in the preprocess folder in shoeeg library.