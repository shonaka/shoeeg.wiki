## EEGLAB when installing plugins

When you newly installed some plugins, it sometimes give you a weird error whenever you click the workspace in MATLAB.
This is most likely from the "strjoin" or some similar function that has a same name as the MATLAB function.
In order to solve this issue, just type "open strjoin (or whatever the function causing the problem)" and delete that one in the newly installed plugin folder.