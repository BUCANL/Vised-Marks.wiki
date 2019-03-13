**Table of Contents**

- [Vised Marks Structure](#vised-marks-structure)
- [time_info](#time_info)
- [chan_info](#chan_info)
- [comp_info](#comp_info)
- [Manual Marks](#manual-marks)
- [Useful Commands](#useful-commands)

# Vised Marks Structure
Vised Marks is composed of a series of structures found within the EEG structure. The main structure is called **marks** but the basis is composed of three main structures - one for time, one for channels and one for components.  

```
>> EEG.marks

ans = 

    time_info: [1x8 struct]
    chan_info: [1x4 struct]
    comp_info: [1x1 struct]
```

![markschartcorrectnums](http://www.cosc.brocku.ca/~tk11br/vised_marks_wiki/markschartcorrectnums.png)

Each of the info structures also contains some sub structures containing more information about each mark type.

# time_info
The time info structure is good for storing information on times or periods of data which need to be removed or otherwise isolated. If removed this will create a time jump boundary and effects all of the channels during this time period. The visually annotation will appear as a coloured bar across the time windows that follow the criteria.
The time info structure contains the following fields:
* **Label**: The name of the time mark, usually based off the rejection criteria, or is the **manual** label.
* **Color**: Color of the highlighted mark in the *visually edit in scroll plot* display. Described with [R G B].
* **Flags**: The array containing a 0 or 1 for each point of time data. 1 indicating this point will be marked. An example would be to flag time before event markers start, indicating pre-task time.

# chan_info  
The channel info structure is good for storing information on particular channels which need to be removed or otherwise isolated. The visual annotation changes the colour of the data plot line, and places a tag on the left side of the window by the channel name. 
The channel info structure contains the following fields:
* **Label**: The name of the time mark, usually based off the rejection criteria, or is the **manual** label.
* **Line Color**: Color of channel plot line in the *visually edit in scroll plot* display. Described with [R G B].  
:star: Typically, use a lighter color to *"grey out"* bad channels.
* **Tag Color**: Color of channel tag located by the channel name in the *visually edit in scroll plot* display. Described with [R G B].  
* **Order** :  When plotting the scalp channels with the vised scroll plot, this determines the Z-axis location of the trace. Values below 0 appear behind the time marks and values above 0 appear in front of the time marks. This is used to determine which type of channel marks appear in front of others in the scroll plot. If a particular channel is marked for multiple reasons, the mark with the highest order value will be drawn last, which means only the color for the highest ranked mark will be visible.
* **Flags**: The array containing a 0 or 1 for each channel, 1 indicating this channel will be marked. An example would be to flag channels that share too much correlation, indicating a bridged pair. 

# comp_info  
The component info structure is good for storing information on particular component which need to be removed or otherwise isolated. It works the same way as the channel info structure. The visually annotation changes the colour of the data plot line, and places a tag on the left side of the window by the component name. 
The component info structure contains the following fields:
* **Label**: The name of the component mark, usually based off the rejection criteria, or is the **manual** label.
* **Line Color**: Color of component plot line in the *visually edit in scroll plot / ICA* display. Described with [R G B].  
:star: Typically, use a lighter color to *"grey out"* bad components.
* **Tag Color**: Color of component tag located by the channel name in the *visually edit in scroll plot / ICA* display. Described with [R G B].  
* **Order** :  When plotting the components with the vised scroll plot, this determines the Z-axis location of the trace. Values below 0 appear behind the time marks and values above 0 appear in front of the time marks. This is used to determine which type of component marks appear in front of others in the scroll plot. If a particular component is marked for multiple reasons, the mark with the highest order value will be drawn last, which means only the color for the highest ranked mark will be visible.
* **Flags**: The array containing a 0 or 1 for each component. 1 indicating this component will be marked. An example would be to flag components that do not replicate across parallel AMICA runs.  

# Manual Marks

This is the first mark (index 1) for each of the info structures (time_info, chan_info, and comp_info), and is created with the *label*  **manual**. This structure is usually a dependent array based off of the combined indices of all the other independent flag structures. See [Creating Marks by Script](https://github.com/BUCANL/Vised-Marks/wiki/vised) to find the code that does this. The examples below show how **manual** is the sum of the other marks.

***

**Example of Time Flags**   

| Time Points     | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|-----------------|---|---|---|---|---|---|---|---|---|----|
| Flag Criteria 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0  |
| Flag Criteria 2 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0  |
| Manual          | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0  |

**Example of Channel/Component Flags**  

| Channel | Flag Criteria 1 | Flag Criteria 2 | Manual |
|---------|-----------------|-----------------|--------|
| 1       | 1               | 0               | 1      |
| 2       | 1               | 0               | 1      |
| 3       | 1              | 1               | 1      |
| 4       | 0               | 0               | 0      |
| 5       | 0               | 0               | 0      |
| 7       | 0               | 1               | 1      |
| 8       | 0               | 0               | 0      |
| 9       | 0               | 1               | 1      |
| 10      | 1               | 1               | 1      |

# Useful Commands
Since most marks structures are simply composed of 0's or 1's there are some useful commands that can be used to quickly isolate the marks. The examples below show how the indices of the **manual** flagged channels can be identified from the **marks** structure, so that they can be removed or modified as desired.

**NOTE:** If you are looking to write your own scripts using custom marks, these commands will be needed.

|  Command   |              Description              |              Example              |
|------------|---------------------------------------|-----------------------------------|
| find() | Will find all of the 1's in the array and return their indexes. This can be used to find out which channels will be removed. | x  = find(EEG.marks.chan_info(1).flags); |
| find~() | Will find all of the 1's in the array and return their indexes. This can be used to find out which channels will be remaining. | x  = find~(EEG.marks.chan_info(1).flags); |
| length() | Will return the length of the array. This can be used to find the number of channels. | x  = length(EEG.marks.chan_info(1).flags); |
| find() + length() | Will find how many indices have been marked. This can be used to find out how many channels will be removed. | x  = length(find(EEG.marks.chan_info(1).flags)); |

The marks structure can also take any value between 0 and 1. If the value is not zero it is considered flagged, and as the decimal increases towards 1, the opacity of the mark is increased so that at 1 the mark is in full color and at 0.5 the mark is 50% transparent. This is useful when showing how a particular condition varies throughout time. For example you could normalise the model likelihood values of an AMICA run, so that time periods with low model contribution appear more transparent while areas with high model contribution appear more opaque.
*** 

*Updated/Verified by Mike Cichonski on 2019-02-27*

[ :house: **Return to Main Page**](https://github.com/BUCANL/Vised-Marks/wiki)