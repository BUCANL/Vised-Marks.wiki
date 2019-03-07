The functions used in this extension can be summarised into two categories: **Marks** and **Vised**. The **Marks** functions deal with manipulating the data using the EEG.marks structure, and making sure it is synchronized with the rest of the EEG structure. The **Vised** functions deal with plotting, visualizing, and interacting with the data using the vised scroll plot, as well as setting up all the configuration parameters to perform these functions. There is also a top-level function, **eegplugin_vised_marks()**, that sets up the drop-down GUI menus.

# Marks
* **branch_func**  
  * **marks_eeg_regepochs.m**  
    * Convert a continuous dataset into consecutive epochs of a specified regular length by adding dummy events of a specified type and epoch the data around these events. Alternatively, only insert events for extracting these epochs. May be used to split up continuous data for artefact rejection followed by ICA decomposition. The computed EEG.icaweights and EEG.icasphere matrices may then be exported to the continuous dataset and/or to its epoched descendants.  
  * **marks_pop_epoch.m**  
    * Convert a continuous EEG dataset to epoched data by extracting data epochs time locked to specified event types or event indices. May also sub-epoch an already epoched dataset (if sub-epochs are same size or smaller). This pop_function calls epoch(). 
 
* **edit_marks_func** 
  * **marks_add_label.m**  
    * Add a new mark for the specified mark info type.

  * **marks_init.m**  
    * Initialize the EEG.marks structure if it doesn't exist yet. It creates a field for time_info, chan_info, and comp_info with nothing initially flagged. 


* **epoch_func** 
  * **marks_continuous2epochs.m**  
    * Convert a continuous dataset into consecutive epochs of a specified regular length by adding dummy events of a specified type and epoch the data around these events. Alternatively only insert events for extracting these epochs. May be used to split up continuous data for artefact rejection followed by ICA decomposition. The computed EEG.icaweights and EEG.icasphere matrices may then be exported to the continuous dataset and/or to its epoched descendants.  

  * **marks_epochs2continuous.m**  
    * Concatenate a windowed dataset (EEG.trials  1) back into a continuous dataset.  


* **measure_func** 
  * **chan_neighbour_r.m**  
    * Find channels with an unusually high correlation (bridged) or an unusually low correlation (low_r) to a specified number of neighbouring channels, given a specific set of criteria.

  * **chan_variance.m**  
    * Returns an array of variance values for each channel. The variance measure could be the standard deviation (default), the absolute distance from the mean, or the deviation from the mean of the spectral distribution.

  * **fisherz.m**  
    * Takes an R value as input and transforms it into a Z-score using the Fisher's Z-transform.

  * **marks_array2flags.m**  
    * Takes an array of values corresponding to the size of one of the dimensions of the EEG.data array as input, and adds marks to the EEG.marks structure based on a specified set of criteria applied to the input array. If the criteria is met for a given time point or channel, the corresponding index is flagged.

  * **values2flags.m**  
    * Takes an array of values corresponding to the size of one of the dimensions of the EEG.data array as input, and adds marks to the EEG.marks structure based on a specified set of criteria applied to the input array. If the criteria is met for a given time point or channel, the corresponding index is flagged. *(deprecated)*.

* **misc_func** 
  * **marks_bound2flag.m**  
    * Change all flag values within specified bounds to 1 for a given flag array. This function is used by pop_marks_event_gap() and pop_marks_flag_gap().

  * **marks_label2index.m**  
    * Returns an array of either the flag values for a particular label type, or the indices of the flag values that are equal to 1 (or greater than zero in the case of a continuous mark), or the indices of the boundaries where the specified mark changes from 0 to 1 or vice versa.  

  * **marks_match_label.m**  
    * Find all label names that contain a specified sub-label.

  * **marks_moveflags.m**  
    * Add a set of new non-data channels to the EEG.data array that reflect the EEG.marks.time_info flags, or move a set of non-data channels that reflect the time_info flags back into the EEG.marks.time_info structure.

  * **mrgovlpnts.m**  
    * Merge two EEG.marks flag arrays into one, such that the resulting array still only contains values between 0 and 1. If both flag arrays contain a 0 for a given time point or channel, the corresponding resulting value in the output array will be 0. Otherwise, it will be a 1.

  * **padflags.m**  
    * Add extra padding of a specified number of time points around specified time marks. This padding can be given any value (usually 0.5, but can also be 1).

  * **reject2marks.m**  
    * Transfer the flags from the native eeglab's EEG.reject structure into the vised_marks EEG.marks structure.

  * **trimstd.m**  
    * Calculate the trimmed standard deviation across time points for the EEG.data array (does not work across the channel dimension). 

  * **ve_trimmean.m**  
    * Calculate the trimmed mean across time points or channels for the EEG.data array.

  * **ve_trimstd.m**  
    * Calculate the trimmed standard deviation across time points or channels for the EEG.data array.


* **pop_func** 
  * **pop_continuous2epochs.m**  
    * This function calls marks_continuous2epochs(), but with a popup menu to help set up the input arguments.  

  * **pop_epochs2continuous.m**  
    * This function calls marks_epochs2continuous() when the user selects the option through the drop-down menu in **Tools-> Marks->epoch/concatenate data->Concatenate epochs into continuous data**.

  * **pop_marks_add_label.m**  
    * This function calls marks_add_label(), but with a popup menu to help set up the input arguments.

  * **pop_marks_event_gap.m**  
    * Select an area of time between or around the specified event markers. This may be added to an already existing time_info mark, or a brand new time_info mark could be created.

  * **pop_marks_flag_gap.m**  
    * Select an area of time between a specified set of already existing flagged time marks. Usually, this is meant to identify and mark excessively short periods of time between areas of flagged time periods. This may be added to an already existing time_info mark, or a brand new time_info mark could be created.

  * **pop_marks_merge_labels.m**  
    * Merges two or more marks of specified types into one. Usually, this is used to merge all the different types of marks into the **manual** flag array.

  * **pop_marks_select_data.m**  
    * Select a subset of data corresponding to a specified mark label. This function is also called by navigating to **Tools->Marks->Select data** in the drop down menu and populating all the fields in the menu that pops up. See [Selecting Marks](https://github.com/BUCANL/Vised-Marks/wiki/Selecting-and-Editing-Marks#selecting-marks) for more details. Use this function to remove bad time points, channels, or components from the EEG structure. This function also adjusts the EEG.marks structure indices to match the newly purged EEG.data array.


# Vised
* **branch_func**  
  * **ve_eegplot.m**

    * Scroll (horizontally and/or vertically) through multichannel data. Allows vertical scrolling through channels and manual marking and unmarking of data stretches or epochs for rejection.  
 

* **command_func** 
  * **ve_edit.m**  
    * This function is called whenever a specified key is pressed or the mouse is clicked/moved over an area of the ve_eegplot, and it is meant to edit the data in some way. Usually, this is used for selecting and deselecting time periods, channels, and components to be marked for rejection.
    * If there are no events near the time point of the button press the user is given the option of either entering a new event into the data or toggling a bad channel status. If the "Edit events" check box is selected the string in the "Event type" edit box will be the "type" of the new event (note that while the "Event editing procedure" popup menu is present in this UI it is only populated by "New"). If the "Toggle bad channel status" check box is selected the bad channel status of the channel identified by the label in the "Channel selection" popup menu will alternate (this alternation affects the EEG.chanlocs.badchan field by setting it to 0 or 1).
    * If there are events close to the time point of the button press the user is given the option of selecting among existing events (within +/-20 points of the button press) using the "Event close to press" popup menu, then perform a procedure listed in the "Event editing procedure" (New, Edit, Delete). Note: In this case if a new event name is entered into the "Event type" edit box the only procedure that makes sense is "New", but the other options are still available in the "Event editing procedure" popup box and will produce errors if used.

  * **ve_update.m**  
    * This function is meant to update the EEG.marks structure to reflect the changes made using the ve_eegplot. This function is called upon pressing the **Update EEG structure** button.


* **config_func**
  * **init_vised_config.m**  
    * This re-initializes the vised configuration that specifies the parameters for displaying the ve_eegplot to the default values.

  * **propgrid2visedconfig.m**  
    * Save the property grid parameters that the user input into the vised_config property grid menu to the vised_config structure. This is typically called whenever the vised_config property grid menu is closed by pressing **Ok**.

  * **update_config.m**  
    * Update a specified vised_config field. 

  * **visedconfig2propgrid.m**  
    * Populate the vised_config property grid with the parameters from the vised_config structure. This is typically called whenever the vised_config property grid menu is opened.


* **external**
  * **Property Grid:**  This folder contains many functions that are used but they are not unique and were not developed for this plugin.

* **misc_func** 
  * **object2varargin.m**  
    * Changes a structure into a cell of key/value pairs to be used as a variable argument input into a given function. Currently, this function is only used by pop_vised()

  * **struct2text_ve.m**  
    * Save the fields from the vised_config property grid to a formatted *.cfg text file. 

  * **text2struct_ve.m**  
    * Read a formatted *.cfg text file into the vised_config property grid.


* **pop_func** 
  * **pop_edit_vised_config.m**  
    * This function displays a popup menu to help set up the input arguments, and then calls propgrid2visedconfig() . This is the menu you get by navigating to **File-Vised Configuration**.

  * **pop_ve_edit.m**  
    * Set parameters for editing events from the ve_eegplot figure window.
    * If there are no events near the time point of the button press the user is given the option of either entering a new event into the data or toggling a bad channel status. If the "Edit events" check box is selected the string in the "Event type" edit box will be the "type" of the new event (note that while the "Event editing procedure" popup menu is present in this UI it is only populated by "New"). If the "Toggle bad channel status" check box is selected the bad channel status of the channel identified by the label in the "Channel selection" popup menu will alternate (this alternation affects the EEG.chanlocs.badchan field by setting it to 0 or 1).
    * If there are events close to the time point of the button press the user is given the option of selecting among existing events (within +/-20 points of the button press) using the "Event close to press" popup menu, then perform a procedure listed in the "Event editing procedure" (New, Edit, Delete). Note: In this case if a new event name is entered into the "Event type" edit box the only procedure that makes sense is "New", but the other options are still available in the "Event editing procedure" popup box and will produce errors if used.

  * **pop_vised.m**  
    * Collect variables for visual editing of the scroll plot. This creates a popup menu with the current vised_config structure loaded into the property grid. This is the menu you get by navigating to **Edit-Visually edit in scroll plot**.


*** 

*Updated/Verified by Mike Cichonski on 2019-03-07*

[ :house: **Return to Main Page**](https://github.com/BUCANL/Vised-Marks/wiki)  