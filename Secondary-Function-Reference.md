## version = eegplugin_vised_marks(fig, try_strings, catch_strings)
```
eegplugin_vised_marks() -Include the appopriate path to access plugin 
functions and add the relevant vised_marks callbacks to EEGLAB GUI menu
items at EEGLAB start time.


Usage:
 >> eegplugin_vised_marks(fig,try_strings,catch_strings);

Graphical Interface:
This function adds the following menu items to the EEGLAB GUI at start
time:
  File >
      vised configuration
  Edit >
      Visually edit in scroll plot
  Tools >
      Marks >
          Epoch/concatenate data >
              Epoch data into regular intervals
              Concatenate epochs into continuous data
          Edit marks >
              Collect "reject" structure into "marks" structure
              Mark flag gaps
              Mark event gaps
              Combine flag types
              Add/remove/clear marks flag type
          Select data
          
Required Inputs:
  fig             = handle of the main EEGLAB window
  try_string      = see: https://sccn.ucsd.edu/wiki/A07:_Contributing_to_EEGLAB#Creating_an_eegplugin_function
  catch_string    = see: https://sccn.ucsd.edu/wiki/A07:_Contributing_to_EEGLAB#Creating_an_eegplugin_function

Optional Inputs:

Outputs:

Notes: This file is only called by eeglab.m at start time.

Typical use:

See also: eeglab, pop_vised

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA




```

## [EEG,com]=pop_marks_event_gap(EEG,event_type,crit_dur_ms,new_label,new_color,varargin)
```
This function seeks to mark periods of time based on event distances.
These distances can be relative to one another, or the lack of events
after periods of time.

Output:
EEG - Standard EEG structure with new mark
com - Command for EEG.history

Input:
EEG         - Standard EEG structure
event_type  - Cell array of strings. If exact is off, used for pattern matching
crit_dur_ms - Integer in ms. Duration marks must respect. Based on other options
              marks must be within or outside this duration.
new_label   - String new mark name
new_color   - Array size 3 for color, e.g. [0.5 0.5 0.5]

Varargs:
exact        - String; one of: 'on', 'off'. If off, pattern matching can
               be used based on mark_label.
ref_point    - String; one of: 'both', 'first', 'second'. Controls
               offsets argument.
offsets      - Array size two (e.g. [-1 1]). Allows for marking outside
               of gaps. This is done relative to the reference point.
               In the case of the ref_point being 'both' the first
               element is the offset backwards in time, the second is
               forward in time.
invert_flags - String; one of: 'on', 'off'. Invert selection.
critdir      - String; one of: 'max', 'min'. If max, after an event,
               there must be another event within crit_dur_ms. Otherwise
               time is then flagged. If min, after an event, if another
               event fires before crit_dur_ms has finished, time is then
               marked.
interval     - Either 'off', or an ordered cell array representing the
               start and stop points of some interval. Can be used to
               mark rest or break periods inside of a task. Elements of
               the ordered cell array must be the same as event_type.

```

## [EEG,com]=pop_continuous2epochs(EEG,varargin)
Documentation needed.

## [EEG,com]=pop_marks_flag_gap(EEG,mark_label,crit_dur_ms,new_label,new_color,varargin)
```
This function searches a given mark and looks for gaps smaller than a given
size and creates a new annotation that 'marks' these gaps. This is then
used to search for epochs of time that are too small to consider for artefact
rejection techniques. By merging the newly created mark into the manual mark
these small periods of time can be rejected.

Output:
EEG - Standard EEG structure.
com - Command that was run for EEG.history to display

Input:
EEG         - Standard EEG structure
mark_label  - Cell array of String; Mark that is current being
              investigated.
crit_dur_ms - Minimum amount of time that must exist between blocks
new_label   - String; label
new_color   - Array size 3; e.g. [0.5 0.5 0.5]

Vararg:
exact        - String; one of: 'on', 'off'. If off, pattern matching can
               be used based on mark_label.
ref_point    - String; one of: 'both', 'first', 'second'. Controls
               offsets argument.
offsets      - Array size two (e.g. [-1 1]). Allows for marking outside
               of gaps. This is done relative to the reference point.
               In the case of the ref_point being 'both' the first
               element is the offset backwards in time, the second is
               forward in time.
invert_flags - String; one of: 'on', 'off'. Invert selection.

```

## [EEG,com]=pop_marks_select_data(EEG,infotype,indexes,varargin)
```
mark structure queries. Typically used to purge: time, components, and
channels. Can also be used to select given portions of the data.

Output:
EEG - New EEG structure.
com - EEG.history output

Input:
EEG      - Standard EEG structure
infotype - String; one of: 'time_info', 'comp_info', 'chan_info'
indexes  - Typically kept empty if using the marks structure to select
           data. Otherwise allows for further subselection of time
           periods.

Varargs:
labels - Cell array of Strings; which marks labels inside of infotype to
         reduce the data by.
exact  - String; one of: 'on', 'off'. If off, allows for pattern matching
remove - String; one of: 'on', 'off'. If on, EEG structure is reduced
         based on labels queries.
gui    - String; one of: 'on', 'off'

```

## [marks_struct,com]=pop_marks_add_label(marks_struct,varargin)
Documentation needed.

## [EEG,com]=pop_epochs2continuous(EEG)
Documentation needed.

## [EEG,com]=pop_marks_merge_labels(EEG,infotype,labels,varargin)
```
Function which takes a variable amount of marks structures and merges
them into a targeted mark. Typically this is used to merge all
artefactual labels into a single annotation representing rejected time
across all reasons.

Output:
EEG - Standard EEG structure with marks structure modified
com - Command ran for the purposes of EEG.history

Input:
EEG      - Standard EEG structure
infotype - String; one of: 'time_info', 'chan_info', 'comp_info'
labels   - Cell array of strings to be merged.

Varargs:
target_label - String; which label are marks merged into. Default is
               manual.

```

## marks_struct = marks_add_label(marks_struct,info_type,mark_prop)
```
This function creates a given mark and returns the entire mark structure
modified to include it.
Output:
marks_struct - Modified marks structure. Use this to write to EEG.marks
Input:
marks_struct - Reference to current marks structure. Typically EEG.marks
info_type    - String; one of: 'chan_info', 'comp_info', 'time_info'
mark_prop    - Cell array of options to create a mark. Order MATTERS.
               ORDER FOR CHAN/COMP
               label=mark_prop{1};
               line_color=mark_prop{2};
               tag_color=mark_prop{3};
               order=mark_prop{4};
               flags=mark_prop{5};
               ORDER FOR TIME:
               label=mark_prop{1};
               line_color=mark_prop{2};
               flags=mark_prop{3};
```

## marks_struct = marks_init(datasize,ncomps)
Documentation needed.

## [EEG] = marks_continuous2epochs(EEG, varargin)
```
ADAPTED FROM eeg_regepochs()

Optional inputs:
    'recurrence' - [in s] the regular recurrence interval of the dummy
                   events used as time-locking events for the 
                   consecutive epochs {default: 1 s}
    'limits'     - [minsec maxsec] latencies relative to the time-locking
                   events to use as epoch boundaries. Stated epoch length 
                   will be reduced by one data point to avoid overlaps 
                   {default: [0 recurrence_interval]}

See also: pop_editeventvals(), pop_epoch(), rmbase();

Authors: Hilit Serby, Arnaud Delorme & Scott Makeig, SCCN/INC/UCSD, Sep 02, 2005

Copyright (C) Hilit Serby, SCCN, INC, UCSD, Sep 02, 2005, hilit@sccn.ucsd.edu

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA

```

## EEG=marks_epochs2continuous(EEG)
Documentation needed.

## EEG = marks_eeg_regepochs(EEG, varargin)
```
eeg_regepochs() - Convert a continuous dataset into consecutive epochs of 
                  a specified regular length by adding dummy events of type 
                  and epoch the data around these events. Alternatively
                  only insert events for extracting these epochs.
                  May be used to split up continuous data for
                  artifact rejection followed by ICA decomposition.
                  The computed EEG.icaweights and EEG.icasphere matrices
                  may then be exported to the continuous dataset and/or 
                  to its epoched descendents.
Usage:
    >> EEGout = eeg_regepochs(EEG); use defaults
    >> EEGout = eeg_regepochs(EEG, 'key', val, ...); 

Required input:
    EEG                 - EEG continuous data structure (EEG.trials = 1)

Optional inputs:
    'recurrence' - [in s] the regular recurrence interval of the dummy
                   events used as time-locking events for the 
                   consecutive epochs {default: 1 s}
    'limits'     - [minsec maxsec] latencies relative to the time-locking
                   events to use as epoch boundaries. Stated epoch length 
                   will be reduced by one data point to avoid overlaps 
                   {default: [0 recurrence_interval]}
    'rmbase'     - [NaN|latency] remove baseline (s). NaN does not remove
                   baseline. 0 remove the pre-0 baseline. To
                   remove the full epoch baseline, enter a value
                   larger than the upper epoch limit. Default is 0.
    'eventtype'  - [string] name for the event type. Default is 'X'
    'extractepochs' - ['on'|'off'] extract data epochs ('on') or simply
                   insert events ('off'). Default is 'on'.

Outputs:
    EEGout              - the input EEG structure separated into consecutive 
                          epochs.

See also: pop_editeventvals(), pop_epoch(), rmbase();

Authors: Hilit Serby, Arnaud Delorme & Scott Makeig, SCCN/INC/UCSD, Sep 02, 2005

Copyright (C) Hilit Serby, SCCN, INC, UCSD, Sep 02, 2005, hilit@sccn.ucsd.edu

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA

```

## [EEG, indices, com] = marks_pop_epoch( EEG, events, lim, varargin );
```
pop_epoch() - Convert a continuous EEG dataset to epoched data by extracting
              data epochs time locked to specified event types or event indices. 
              May also sub-epoch an already epoched dataset (if sub-epochs are 
              same size or smaller). This pop_function calls epoch().
Usage:
  >> OUTEEG = pop_epoch( EEG); pop-up a data entry window
  >> OUTEEG = pop_epoch( EEG, events, timelimits);
  >> [OUTEEG, indices] = pop_epoch( EEG, typerange, timelimits,'key1', value1 ...);

Graphic interface:
  "Time-locking event type(s)" - [edit box] Select 'Edit > Event values' 
               to see a list of event.type values; else use the push button.
               To use event types containing spaces, enter in single-quotes.
               epoch() function command line equivalent: 'typerange' 
  "..."      - [push button] scroll event types.
  "Epoch limits" - [edit box] epoch latency range [start, end] in seconds relative
               to the time-locking events. epoch() function equivalent: 'timelim' 
  "Name for the new dataset" - [edit box] 
               epoch() function equivalent: 'newname'
  "Out-of-bounds EEG ..." - [edit box] Rejection limits ([min max], []=none).
               epoch() function equivalent: 'valuelim' 
Inputs:
  EEG        - Input dataset. Data may already be epoched; in this case,
               extract (shorter) subepochs time locked to epoch events.
  typerange  - Cell array of event types to time lock to. 'eventindices'
               {default {} --> time lock epochs to any type of event}
               (Note: An event field called 'type' must be defined in the 
               'EEG.event' structure. The command line argument is
               'eventindices' below).
  timelim    - Epoch latency limits [start end] in seconds relative to 
               the time-locking event {default: [-1 2]}

Optional inputs:
  'eventindices'- [integer vector] Extract data epochs time locked to the 
               indexed event numbers. 
  'valuelim' - [min max] or [max]. Lower and upper bound latencies for 
               trial data. Else if one positive value is given, use its 
               negative as the lower bound. The given values are also 
               considered outliers (min max) {default: none}
  'verbose'  - ['yes'|'no'] {default: 'yes'}
  'newname'  - [string] New dataset name {default: "[old_dataset] epochs"}
  'epochinfo'- ['yes'|'no'] Propagate event information into the new
               epoch structure {default: 'yes'}
	'startpnt' - ['yes'|'no'] add 'startpnt' field to epoch structure. 'startpnt'
				 holds the data point index into the continuous data where eachepoch
				 began {default: 'yes'}
  
Outputs:
  OUTEEG     - output dataset
  indices    - indices of accepted events

Authors: Arnaud Delorme and Hilit Serby, SCCN, INC, UCSD, 2001

See also: eeglab, epoch

deprecated
  'timeunit' - Time unit ['seconds'|'points'] If 'seconds,' consider events 
               times to be in seconds. If 'points,' consider events as
               indices into the data array. {default: 'points'}

Copyright (C) 2001 Arnaud Delorme, Salk Institute, arno@salk.edu

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA

01-25-02 reformated help & license -ad 
02-13-02 introduction of 'key', val arguments -ad
02-13-02 rereferencing of events -ad
03-18-02 interface and debugging -ad
03-27-02 interface and debugging -ad & sm

```

## [critrow,critcol,rowind,colind]=values2flags(EEG,inmeasure,flagdir,flagzcrit,critdir,critmethod,critvalue,chan_win_sd,varargin)
Documentation needed.

## [outarray,outind,out_dist]=marks_array2flags(inarray,varargin)
```
This function takes an array typically created by chan_variance or
chan_neighbour_r and marks either periods of time or sources as outliers.
Often these discovered time periods are artefactual and are  marked as such.

An array of values representating the distribution of values inside an
epoch are passed to the function. Next, these values are put through one
of three outlier detection schemes. Epochs that are outliers are marked
as 1's and are 0 otherwise in a second data array. This array is then
averaged column-wise or row-wise. Column-wise averaging results in
flagging of time, while row-wise results in rejection of sources. This
averaged distribution is put through another round of outlier detection.
This time, if data points are outliers, they are flagged.

Output:
outarray - Mask of periods of time that are flagged as outliers
outind   - Array of 1's and 0's. 1's represent flagged sources/time. 
           Indices are only flagged if out_dist array fall above a second
           outlier threshhold.
out_dist - Distribution of rejection array. Either the mean row-wise or
           column-wise of outarray.

Input:
inarray - Data array created by eiether chan_variance or chan_neighbour_r

Varargs:
init_dir     - String; one of: 'pos', 'neg', 'both'. Allows looking for
               unusually low (neg) correlations, high (pos) or both.
flag_dim     - String; one of: 'col', 'row'. Col flags time, row flags 
               sources.
init_method  - String; one of: 'q', 'z', 'fixed'. See method section. 
init_vals    - See method section.
init_crit    - See method section.
flag_method  - String; one of: 'q', 'z', 'fixed'. See method section.
               Second pass responsible for flagging aggregate array.
flag_vals    - See method section. Second pass for flagging.
flag_crit    - See method section. Second pass for flagging.
plot_figs    - String; one of: 'on', 'off'.
title_prefix - String prefix to add to each figure.
trim         - Numerical value of trimmed mean and std. Only valid for z.

Methods:
fixed - This method does no investigation if the distribution. Instead
        specific criteria are given via vals and crit. If fixed
        is selected for the init_method option, only init_vals should be
        filled while init_crit is to be left empty. This would have the
        effect of marking some interval, e.g. [0 50] as being an outlier.
        If fixed is selected for flag_method, only flag_crit should be
        filled. This translates to a threshhold that something must pass
        to be flagged. i.e. if 0.2 (20) of channels are behaving as
        outliers, then the period of time is flagged. Conversely if
        flag_dim is row, if a source is bad 20of the time it is marked
        as a bad channel.

q     - Quantile method. init_vals allows for the specification of which
        quantiles to use, e.g. [.3 .7]. When using flag_vals only specify
        one quantile, e.g [.7]. The absolute difference between the
        median and these quantiles returns a distance. init_crit and
        flag_crit scales this distance. If values are found to be outside
        of this, they are flagged.

z     - Typical Z score calculation for distance. Vals and crit options
        not used for this methodology. See trim option above for control.

```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/marks/measure_func/fisherz.m
No functions found.

## [EEG,m_neigbr_r,chandist,y,chan_win_sd]=chan_neighbour_r(EEG,nneigbr,method,varargin)
```
This function computes the correlation matricies to be passed to markup functions
to either reject periods of time or individual sources.

Output:
EEG         - Standard EEG structure
m_neighbr_r - Data array to pass to flagging function
chandist    - Matrix storing distance between channels
y           - Sorted list of channel distances
chan_win_sd - Std of EEG.data for quick use (not really necessary)

Input:
EEG     - Standard EEG structure 
nneigbr - Number of neighbours to compare in open interval
method  - String; one of: 'max', 'mean', 'trimmean'. This is the function
          which aggregates the neighbours into one value.

Vararg:
chan_inds  - Arrau pf 1's and 0's marking which channels to consider. See epoch_inds.
epoch_inds - Array of 1's and 0's marking epochs to consider. Typically
             this array is created via marks_label2index.
plot_figs  - String; one of: 'on', 'off'.

```

## [EEG,data_sd]=chan_variance(EEG,varargin)
```
This function creates data arrays from an epoched EEG structure to eventually
be flagged by the marks_array2flags function.
Output:
EEG - EEG Structure
data_sd - Data array for further processing
Input:
EEG - Standard EEG structure
'datafield'  - If 'data' is pair, output array is created with EEG data. 
               Otherwise, it is created via ICA data
'epoch_inds' - Array of 1's and 0's marking epochs to consider. Typically
               this array is created via marks_label2index.
'plot_figs'  - String; one of: 'on', 'off'. Default off.
'varmeasure' - String; one of: 'sd', 'absmean', 'spect'. Methodology for
               value that will represent the epoch.
'detrending' - String; one of: 'on', 'off'. Detrend epochs.
'spectrange' - Array of double, length 2. e.g. [0 7].
               Only valid for varmeasure spect.
```

## trim_std = ve_trimstd(data,ptrim,dim)
Documentation needed.

## trm_m = ve_trimmean(data,ptrim,dim)
Documentation needed.

## out=trimstd(data,percent)
Documentation needed.

## EEG=reject2marks(EEG)
Documentation needed.

## EEG=marks_moveflags(EEG,movetype)
```
movetype  1=append marks structure to the data array.
          2=take appended marks from data array back to marks structure.

```

## flags=padflags(EEG,flags,npad,varargin)
```
Function which given an array 'flags' of values, prepends and appends a value
around a given nonzero block of data in the given array.
This value can be customized via the vararg 'value'. (e.g. 'value',0.5)
```

## outPnts=mrgOvlPnts(inPnts)
Documentation needed.

## flags=marks_bound2flag(bounds,flags)
Documentation needed.

## new_labels=marks_match_label(sub_labels,all_labels)
Documentation needed.

## out_array=marks_label2index(marks_struct,labels,out_type,varargin)
```
Returns an array of either the flag values for a particular label type, 
or the indices of the flag values that are equal to 1 (or greater than 
zero in the case of a continuous mark), or the indices of the boundaries 
where the specified mark changes from 0 to 1 or vice versa.

Arguments
  marks_struct - Reference to which marks struct. (e.g. EEG.marks.time_info)
  labels       - Cell of strings of which labels to consider
  out_type     - String; one of: flags, indexes, bounds

Optional arguments
  invert - String; one of: on, off. If on, the inverse of the query
  exact  - String; one of: on, off. If on, labels argument must exactly match 


```

## ve_edit(varargin)
Documentation needed.

## EEG = ve_update(EEG)
Documentation needed.

## [EEG,com]=pop_vised(EEG, varargin)%data_type, chan_index, event_type, varargin)
```
FRONT MATTER...

pop_VisEd() - Collect variables for visual editing.

Usage: 
  >>  EEG = pop_VisEd( EEG, chan_index, event_type,varargin);

  chan_index   - EEG channels to display in eegplot figure window while editing events and identifying bad channels.
  event_type   - Event types to display in eegplot figure window while editing events and identifying bad channels.
   
Outputs:
  EEG  - output dataset

UI for selecting EEG channels and event types to be displayed in eegplot
figure window while editing events and identifying bad channels.

Calls function EEG=VisEd(EEG,chan_index,event_type);

See also:
  EEGLAB 

Copyright (C) <2008>  <James Desjardins> Brock University

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA

START MAIN FUNCTION...
```

## g=pop_ve_edit(g, Latency, EventType, EventIndex, Proc)
```
pop_fig_EditEvent() - Set parameters for editing events from the eegplot figure window.

Usage:
  >>  g = pop_fig_EditEvent(data, g, Latency, EventType, EventIndex, Proc);

Inputs:
  data       - EEG channel data being displayed in eegplot figure window.
  g          - eegplot UserData
  Latency    - data point of button press.
  EventType  - Label of selected or new event.
  EventIndex - Index of Event to be edited (0 if creating new event).
  Proc       - procedure to use on selected event (New, Edit, Delete).

Outputs:
  EEG  - output dataset

If there are no events near the time point of the button press the user
is given the option of either entering a new event into the data or
toggling a bad channel status. If the "Edit events" check box is selected
the string in the "Event tupe" edit box will be the "type" of the new
event (note that while the "Event editing procedure" popup menu is
present in this UI it is only populated by "New"). If the "Toggle bad
channel status" check box is selected the bad channel status of the
channel identified by the label in the "Channel selection" popup menu
will alternate (this alternation affects the EEG.chanlocs.badchan field
by setting it to 0 or 1).

If there are events close to the time point of the button press the user
is given the option of selecting among existing events (within +/-20
points of the button press) using the "Event close to press" popup menu,
then perform a procedure listed in the "Event editing procedure" (New,
Edit, Delete). Note: In this case if a new event name is entered into
the "Event type" edit box the only procedure that makes sense is "New",
but the other options are still available in the "Event editing procedure"
popup box and will produce errors if used.


See also:
  EEGLAB, eegplot, VisEd

Copyright (C) <2008>  <James Desjardins> Brock University

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA



```

## vised_config = pop_edit_vised_config(fname)
```
pop_runhtb() - Run history template on multiple data files.
See runhtb for more details.

Usage:
  >>  com = pop_runhtb(execmeth,HistFName,HistFPath,BatchFName,BatchFPat);

Inputs:
  execmeth     - Execution method. "serial" = run batch serial mode using
                 for loop, "parallel" = run batch in parallel mode using
                 parfor loop (requires Matlab PCT).
  HistFName    - Name of history template file.
  HistFPath    - Path of history template file.
  BatchFName   - Name of batch files.
  BatchFPath   - Path of batch files
   
Outputs:
  com             - Current command.

See also:
  savehtb 


Copyright (C) <2006>  <James Desjardins>

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA

$Log: pop_runhtb.m edit history...


get rid of globals


```

## vised_config = propgrid2visedconfig(propgrid,visedconfig)
Documentation needed.

## vised_config=init_vised_config
Documentation needed.

## properties = visedconfig2propgrid(vised_config)
Documentation needed.

## update_config(config_name,option_string)
Documentation needed.

## example_propertygrid
```
Demonstrates how to use the property pane.

See also: PropertyGrid

Copyright 2010 Levente Hunyadi
```

## s = var2str(value)
```
Textual representation of any MatLab value.

Copyright 2009 Levente Hunyadi
```

## value = nestedfetch(obj, name)
```
Fetches the value of the named property of an object or structure.
This function can deal with nested properties.

Input arguments:
obj:
   the handle or value object the value should be assigned to
name:
   a property name with dot (.) separating property names at
   different hierarchy levels
value:
   the value to assign to the property at the deepest hierarchy
   level

Example:
   obj = struct('surface', struct('nested', 23));
   value = nestedfetch(obj, 'surface.nested');
   disp(value);  prints 23

See also: nestedassign

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/PropertyGridField.m
No functions found.

## jclass = javaclass(mtype, ndims)
```
Return java.lang.Class instance for MatLab type.

Input arguments:
mtype:
   the MatLab name of the type for which to return the java.lang.Class
   instance
ndims:
   the number of dimensions of the MatLab data type

See also: class

Copyright 2009-2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/JidePropertyGridField.m
No functions found.

## helpdialog(obj)
```
Displays a dialog to give help information on an object.

Examples:
helpdialog char
   gives information of character arrays
helpdialog plot
   gives help on the plot command
helpdialog(obj)
   gives help on the MatLab object obj

See also: helptext, msgbox

Copyright 2008-2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/SampleObject.m
No functions found.

## array = arrayfilter(fun, array)
```
Filter elements of array that meet a condition.

Copyright 2010 Levente Hunyadi
```

## list = javaArrayList(array)
```
Converts a MatLab array into a java.util.ArrayList.

Input arguments:
array:
   a MatLab row or column vector (with elements of any type)

Output arguments:
list:
   a java.util.ArrayList instance

See also: javaArray

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/PropertyType.m
No functions found.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/MatrixEditor.m
No functions found.

## example_matrixeditor
```
Demonstrates how to use the matrix editor.

See also: MatrixEditor

Copyright 2010 Levente Hunyadi
```

## text = helptext(obj)
```
Help text associated with a function, class, property or method.
Spaces are removed as necessary.

See also: helpdialog

Copyright 2008-2010 Levente Hunyadi
```

## ind = strsetmatch(strset, struniversal)
```
Indicator of which elements of a universal set are in a particular set.

Input arguments:
strset:
   the particular set as a cell array of strings
struniversal:
   the universal set as a cell array of strings, all elements in the
   particular set are expected to be in the universal set

Output arguments:
ind:
   a logical vector of which elements of the universal set are found in
   the particular set

Copyright 2010 Levente Hunyadi
```

## strings = strsplit(string, adjoiner)
```
Splits a string into a cell array of strings.

Input arguments:
string:
   a string to split into a cell array
adjoiner:
   string separating each neighboring element

See also: pg_strjoin

Copyright 2008-2009 Levente Hunyadi
```

## obj = constructor(obj, varargin)
```
Sets public properties of a MatLab object using a name-value list.
Properties are traversed in the order they occur in the class definition.

Copyright 2008-2009 Levente Hunyadi
```

## h = findobjuser(fcn, tag)
```
Find handle graphics object with user data check.
Retrieves those handle graphics objects (HGOs) that have the specified
Tag property and whose UserData property satisfies the given predicate.

Input arguments:
fcn:
   a predicate (a function that returns a logical value) to test against
   the HGO's UserData property
tag (optional):
   a string tag to restrict the set of controls to investigate

See also: findobj

Copyright 2010 Levente Hunyadi
```

## example_propertyeditor
```
Demonstrates how to use the property editor.

See also: PropertyEditor

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/Contents.m
No functions found.

## string = pg_strjoin(adjoiner, strings)
```
Concatenates a cell array of strings.

Input arguments:
adjoiner:
   string separating each neighboring element
strings:
   a cell array of strings to join

See also: strsplit, cell2mat

Copyright 2008-2009 Levente Hunyadi
```

## obj = nestedassign(obj, name, value)
```
Assigns the given value to the named property of an object or structure.
This function can deal with nested properties.

Input arguments:
obj:
   the structure, handle or value object the value should be assigned to
name:
   a property name with dot (.) separating property names at
   different hierarchy levels
value:
   the value to assign to the property at the deepest hierarchy
   level

Output arguments:
obj:
   the updated object or structure, optional for handle objects

Example:
   obj = struct('surface', struct('nested', 10));
   obj = nestedassign(obj, 'surface.nested', 23);
   disp(obj.surface.nested);  prints 23

See also: nestedfetch

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/SampleNestedObject.m
No functions found.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/PropertyGrid.m
No functions found.

## result = objectEDT(constructor, varargin)
Documentation needed.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/PropertyEditor.m
No functions found.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/vised_marks/vised/external/PropertyGrid/UIControl.m
No functions found.

## values = getclassfield(objects, field)
```
Field value of each object in an array or cell array.

See also: getfield

Copyright 2010 Levente Hunyadi
```

## arr = javaStringArray(str)
```
Converts a MatLab cell array of strings into a java.lang.String array.

Input arguments:
str:
   a cell array of strings (i.e. a cell array of char row vectors)

Output arguments:
arr:
   a java.lang.String array instance (i.e. java.lang.String[])

See also: javaArray

Copyright 2009-2010 Levente Hunyadi
```

## dependent = getdependentproperties(obj)
```
Publicly accessible dependent properties of an object.

See also: meta.property

Copyright 2010 Levente Hunyadi
```

## [outvar1] = ve_eegplot(data, varargin); % p1,p2,p3,p4,p5,p6,p7,p8,p9)
```
ve_eegplot() - Scroll (horizontally and/or vertically) through multichannel data.
            Allows vertical scrolling through channels and manual marking 
            and unmarking of data stretches or epochs for rejection.
Usage: 
          >> ve_eegplot(data, 'key1', value1 ...); use interface buttons, etc.
     else
          >> ve_eegplot('noui', data, 'key1', value1 ...); no user interface;
                                                        use for plotting
Menu items:
   "Figure > print" - [menu] Print figure in portrait or landscape.
   "Figure > Edit figure" - [menu] Remove menus and buttons and call up the standard
                 Matlab figure menu. Select "Tools > Edit" to format the figure
                 for publication. Command line equivalent: 'noui' 
   "Figure > Accept and Close" - [menu] Same as the bottom-right "Reject" button. 
   "Figure > Cancel and Close" - [menu] Cancel all editing, same as the "Cancel" button. 
   "Display > Marking color" > [Hide|Show] marks" - [menu] Show or hide patches of 
                 background color behind the data. Mark stretches of *continuous* 
                 data (e.g., for rejection) by dragging the mouse horizontally 
                 over the activity. With *epoched* data, click on the selected epochs.
                 Clicked on a marked region to unmark it. Called from the
                 command line, marked data stretches or epochs are returned in 
                 the TMPREJ variable in the global workspace *if/when* the "Reject" 
                 button is pressed (see Outputs); called from pop_eegplot() or 
                 eeglab(), the marked data portions are removed from the current
                 dataset, and the dataset is automatically updated.
    "Display > Marking color > Choose color" - [menu] Change the background marking 
                 color. The marking color(s) of previously marked trials are preserved. 
                 Called from command line, subsequent functions eegplot2event() or 
                 eegplot2trials() allow processing trials marked with different colors 
                 in the TMPREJ output variable. Command line equivalent: 'wincolor'.
    "Display > Grid > ..." - [menu] Toggle (on or off) time and/or channel axis grids 
                 in the activity plot. Submenus allow modifications to grid aspects.
                 Command line equivalents: 'xgrid' / 'ygrid' 
    "Display > Show scale" - [menu] Show (or hide if shown) the scale on the bottom 
                 right corner of the activity window. Command line equivalent: 'scale' 
    "Display > Title" - [menu] Change the title of the figure. Command line equivalent: 
                 'title'
    "Settings > Time range to display"  - [menu] For continuous EEG data, this item 
                 pops up a query window for entering the number of seconds to display
                 in the activity window. For epoched data, the query window asks
                 for the number of epochs to display (this can be fractional). 
                 Command line equivalent: 'winlength'
    "Settings > Number of channels to display" - [menu] Number of channels to display
                 in the activity window.  If not all channels are displayed, the 
                 user may scroll through channels using the slider on the left 
                 of the activity plot. Command line equivalent: 'dispchans'
    "Settings > Channel labels > ..."  - [menu] Use numbers as channel labels or load
                 a channel location file from disk. If called from the eeglab() menu or
                 pop_eegplot(), the channel labels of the dataset will be used. 
                 Command line equivalent: 'eloc_file'
    "Settings > Zoom on/off" - [menu] Toggle Matlab figure zoom on or off for time and
                 electrode axes. left-click to zoom (x2); right-click to reverse-zoom. 
                 Else, draw a rectange in the activity window to zoom the display into 
                 that region. NOTE: When zoom is on, data cannot be marked for rejection.
    "Settings > Events" - [menu] Toggle event on or off (assuming events have been 
                 given as input). Press "legend" to pop up a legend window for events.

Display window interface:
   "Activity plot" - [main window] This axis displays the channel activities.  For 
                 continuous data, the time axis shows time in seconds. For epoched
                 data, the axis label indicate time within each epoch.
   "Cancel" - [button] Closes the window and cancels any data rejection marks.
   "Event types" - [button] pop up a legend window for events.
   "<<" - [button] Scroll backwards though time or epochs by one window length.
   "<"  - [button] Scroll backwards though time or epochs by 0.2 window length.
   "Navigation edit box" - [edit box] Enter a starting time or epoch to jump to.
   ">"  - [button] Scroll forward though time or epochs by 0.2 window length.
   ">>" - [button] Scroll forward though time or epochs by one window length.
   "Chan/Time/Value" - [text] If the mouse is within the activity window, indicates
                 which channel, time, and activity value the cursor is closest to.
   "Scale edit box" - [edit box] Scales the displayed amplitude in activity units.
                 Command line equivalent: 'spacing' 
   "+ / -" - [buttons] Use these buttons to +/- the amplitude scale by 10. 
   "Reject" - [button] When pressed, save rejection marks and close the figure. 
                 Optional input parameter 'command' is evaluated at that time. 
                 NOTE: This button's label can be redefined from the command line
                 (see 'butlabel' below). If no processing command is specified
                 for the 'command' parameter (below), this button does not appear.
   "Stack/Spread" - [button] "Stack" collapses all channels/activations onto the
                 middle axis of the plot. "Spread" undoes the operation.
   "Norm/Denorm" - [button] "Norm" normalizes each channel separately such that all
                 channels have the same standard deviation without changing original 
                 data/activations under EEG structure. "Denorm" undoes the operation.  
                
Required command line input:
   data        - Input data matrix, either continuous 2-D (channels,timepoints) or 
                 epoched 3-D (channels,timepoints,epochs). If the data is preceded 
                 by keyword 'noui', GUI control elements are omitted (useful for 
                 plotting data for presentation). A set of power spectra at
                 each channel may also be plotted (see 'freqlimits' below).
Optional command line keywords:
   'srate'      - Sampling rate in Hz {default|0: 256 Hz}
   'spacing'    - Display range per channel (default|0: max(whole_data)-min(whole_data))
   'eloc_file'  - Electrode filename (as in  >> topoplot example) to read
                   ascii channel labels. Else,
                  [vector of integers] -> Show specified channel numbers. Else,
                  [] -> Do not show channel labels {default|0 -> Show [1:nchans]}
   'limits'     - [start end] Time limits for data epochs in ms (for labeling 
                  purposes only).
   'freqlimits' - [start end] If plotting epoch spectra instead of data, frequency 
                  limits of the display. (Data should contain spectral values).
   'winlength'  - [value] Seconds (or epochs) of data to display in window {default: 5}
   'dispchans'  - [integer] Number of channels to display in the activity window 
                  {default: from data}.  If < total number of channels, a vertical  
                  slider on the left side of the figure allows vertical data scrolling. 
   'title'      - Figure title {default: none}
   'xgrid'      - ['on'|'off'] Toggle display of the x-axis grid {default: 'off'}
   'ygrid'      - ['on'|'off'] Toggle display of the y-axis grid {default: 'off'}
   'ploteventdur' - ['on'|'off'] Toggle display of event duration { default: 'off' }
   'data2'      - [float array] identical size to the original data and
                  plotted on top of it.

Additional keywords:
   'command'    - ['string'] Matlab command to evaluate when the 'REJECT' button is 
                  clicked. The 'REJECT' button is visible only if this parameter is 
                  not empty. As explained in the "Output" section below, the variable 
                  'TMPREJ' contains the rejected windows (see the functions 
                  eegplot2event() and eegplot2trial()).
   'butlabel'   - Reject button label. {default: 'REJECT'}
   'winrej'     - [start end R G B e1 e2 e3 ...] Matrix giving data periods to mark 
                   for rejection, each row indicating a different period
                     [start end] = period limits (in frames from beginning of data); 
                     [R G B] = specifies the marking color; 
                     [e1 e2 e3 ...] = a (1,nchans) logical [0|1] vector giving 
                        channels (1) to mark and (0) not mark for rejection.
   'color'      - ['on'|'off'|cell array] Plot channels with different colors.
                  If an RGB cell array {'r' 'b' 'g'}, channels will be plotted 
                  using the cell-array color elements in cyclic order {default:'off'}. 
   'wincolor'   - [color] Color to use to mark data stretches or epochs {default: 
                  [ 0.7 1 0.9] is the default marking color}
   'events'     - [struct] EEGLAB event structure (EEG.event) to use to show events.
   'submean'    - ['on'|'off'] Remove channel means in each window {default: 'on'}
   'position'   - [lowleft_x lowleft_y width height] Position of the figure in pixels.
   'tag'        - [string] Matlab object tag to identify this eegplot() window (allows 
                   keeping track of several simultaneous eegplot() windows). 
   'children'   - [integer] Figure handle of a *dependent* eegplot() window. Scrolling
                   horizontally in the master window will produce the same scroll in 
                   the dependent window. Allows comparison of two concurrent datasets,
                   or of channel and component data from the same dataset.
   'scale'      - ['on'|'off'] Display the amplitude scale {default: 'on'}.
   'mocap'      - ['on'|'off'] Display motion capture data in a separate figure.
                    To run, select an EEG data period in the scolling display using 
                    the mouse. Motion capture (mocap) data should be
                    under EEG.moredata.mocap.markerPosition in xs, ys and zs fields which are
                    (number of markers, number of time points) arrays.                
                   {default: 'off'}.
   'selectcommand' - [cell array] list of 3 commands (strings) to run when the mouse 
                     button is down, when it is moving and when the mouse button is up.
   'ctrlselectcommand' - [cell array] same as above in conjunction with pressing the 
                     CTRL key.
Outputs:
   TMPREJ       -  Matrix (same format as 'winrej' above) placed as a variable in
                   the global workspace (only) when the REJECT button is clicked. 
                   The command specified in the 'command' keyword argument can use 
                   this variable. (See eegplot2trial() and eegplot2event()). 

Author: Arnaud Delorme & Colin Humphries, CNL/Salk Institute, SCCN/INC/UCSD, 1998-2001

See also: eeg_multieegplot(), eegplot2event(), eegplot2trial(), eeglab()


deprecated 
   'colmodif'   - nested cell array of window colors that may be marked/unmarked. Default
                  is current color only.

Copyright (C) 2001 Arnaud Delorme & Colin Humphries, Salk Institute, arno@salk.edu

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA

Note for programmers - Internal variable structure:
All in g. except for Eposition and Eg.spacingwhich are inside the boxes
gcf
   1 - winlength
   2 - srate 
   3 - children
'backeeg' axis
   1 - trialtag
   2 - g.winrej
   3 - nested call flag
'eegaxis'
   1 - data
   2 - colorlist
   3 - submean    on or off, subtract the mean
   4 - maxfreq    empty [] if no gfrequency content
'buttons hold other informations' Eposition for instance hold the current postition

```

## vised_config=text2struct_ve(fname)
```
text2struct_bc() - Read a formated text file into the workspace as a
batch_config structure.


Usage:
 >> batch_config=text2struct_bc(fname)

Graphical Interface:

Required Inputs:
  fname         = Name of the formated text file to read.

Optional Inputs:

Outputs:
   batch_config = Structure containing parameters for HIstory Template
                  Batching file execution.

See also: pop_loadbatchconfig, pop_batch_edit(), pop_runhtb()

Copyright (C) 2013 BUCANL

Code originally written by Allan Campopiano with contributions from 
James Desjardins and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## struct2text_ve(instruct,savename)
Documentation needed.

## outcell = object2varargin(inobj,exclude)
Documentation needed.

