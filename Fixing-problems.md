## Whenever you click the workspace, it gives a weird pop up error

When you installed some plugins in EEGLAB, it sometimes gives you a weird error whenever you click the workspace in MATLAB.
This is most likely from the "strjoin" or some similar function that has a same name as the MATLAB function.
In order to solve this issue, just type "open strjoin (or whatever the function causing the problem)" and delete that one in the newly installed plugin folder.

## Processed head model in fieldtrip not compatible with EEGLAB dipfit

You need to assign .pos to .pnt in the mesh (or bnd) structure so that EEGLAB dipfit could read the head model you generated.