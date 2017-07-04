Make sure to disable EEG = eeg_checkset(EEG,'chanlocs_homogeneous'); around line 100 - 105.
This will replace the hdmfile to template without using the individual MRI you provided.