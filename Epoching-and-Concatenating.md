# Epoching Data
Epoching data allows time slices to be constructed. It is important to use the following procedure to epoch the data rather than the native EEGLAB method as the Vised implementation makes sure to respect the marks structure.

The pop up will ask you for:  
* Epoch recurrence interval: how separated the epochs will be in seconds (default is 1 sec).  
* Epoch Time limits: the length of time associated with the epoch events in seconds (default is [0 1]), but [-1 0] is also very common in order to collect the first second of data.
* Selection for keeping boundary events in the epochs where they occur: Keep epochs that would be normally dropped if a boundary event existed in them (Default is Yes)
* Specifies the removal of the baseline duration: in seconds from beginning of epoch (Default `""` does not remove baseline)
* And finally the name of the epoch events that are temporarily being added.

# Concatenating Data
Concatenation of data takes no arguments and can be done immediately. If errors are occurring, check the sizes of the EEG.marks.time_info flag arrays. These should be the same size/shape as the EEG.data array. If not, consider saving and then purging marks that are not the same size.

*** 

[ :house: Home](home)