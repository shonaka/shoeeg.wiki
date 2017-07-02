1. Use SPM12 to import multiple DICOM files to make it into one NIFTI (.nii) format file.
* http://www.fil.ion.ucl.ac.uk/spm/software/spm12/
2. Use BrainSuite to perform segmentation.
* http://neuroimage.usc.edu/brainstorm/Tutorials/SegBrainSuite
3. Once loaded into BrainStorm, manually locate coordinates (Nasion, Pre-auricular points, etc)
* http://neuroimage.usc.edu/brainstorm/CoordinateSystems
4. Click Functional Data tab in BrainStorm
5. Load Digitized channel locations
6. Then click on the loaded channel locations and then right click to compute BEM head model
7. Export the Head model to MATLAB to save