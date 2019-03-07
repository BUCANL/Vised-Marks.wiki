**Table of Contents**
- [Epoching Data](#epoching-data)
- [Concatenating Data](#concatenating-data)

# Epoching Data
Epoching data allows time slices to be constructed. It is important to use the following procedure to epoch the data rather then the native EEGLAB method. This method does the exact same thing as the native EEGLAB epoching except it recognizes the new marks structure inside of the EEG structure, and will not accidentally remove it.

To get started go to:
* *Tools -> Marks -> epoch/concatenate data -> Epoch data into regular intervals*

![marksepochcat](http://www.cosc.brocku.ca/~tk11br/vised_marks_wiki/marksepochcat.png)  
The pop up will ask you for:  
* Epoch recurrence interval: how separated the epochs will be in seconds (default is 1 sec).  
* Epoch Time limits: the length of time associated with the epoch events in seconds (default is [0 1]), but [-1 0] is also very common in order to collect the first second of data.
* Selection for keeping boundary events in the epochs where they occur: Keep epochs that would be normally dropped if a boundary event existed in them (Default is Yes)
* Specifies the removal of the baseline duration: in seconds from beginning of epoch (Default `""` does not remove baseline)
* And finally the name of the epoch events that are temporarily being added.
![epochpopup](http://www.cosc.brocku.ca/~tk11br/vised_marks_wiki/epochpopup.png)
After clicking `| Ok |` EEGLAB will prompt you to make a save of the new dataset.    

 ***

**Plotting Options**  

There are many new plotting options available once the data is epoched.
![epochvsnone](http://www.cosc.brocku.ca/~tk11br/vised_marks_wiki/epochvsnone.png)


# Concatenating Data
Similarly to epoching it is important to use the following procedure to concatenate the data rather then the native EEGLAB method. This method does the exact same thing as EEGLAB except it recognizes the new marks structure and will keep it intact. To recombine the epoched data back into continuous form, go to:
* *Tools-> Marks -> epoch/concatenate data -> Concatenate epochs into continuous data*
![concatrsmall](http://www.cosc.brocku.ca/~tk11br/vised_marks_wiki/concatrsmall.png)

Selecting this item will start the concatenation of the file epochs. This might take a little longer than usual, as EEGLAB is also dealing with any of the marks you have created.  

Once the process is complete, EEGLAB will prompt you to save the new dataset.  

*** 

*Updated/Verified by Mike Cichonski on 2019-02-26*

[ :house: Home](home)