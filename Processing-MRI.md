1. Use SPM12 to import multiple DICOM files to make it into one NIFTI (.nii) format file.
* http://www.fil.ion.ucl.ac.uk/spm/software/spm12/
2. Use BrainSuite to perform segmentation.
* http://neuroimage.usc.edu/brainstorm/Tutorials/SegBrainSuite
3. Once loaded into BrainStorm, manually locate coordinates (Nasion, Pre-auricular points, etc)
* http://neuroimage.usc.edu/brainstorm/CoordinateSystems
4. Right click the subject and create BEM surfaces
* Make sure there's no holes. If there's any, make sure to fill holes by right clicking and fill holes.
5. Click Functional Data tab in BrainStorm
6. Load Digitized channel locations
7. Then click on the loaded channel locations and then right click to compute BEM head model
8. Export the Head model to MATLAB to save