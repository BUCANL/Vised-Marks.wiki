**Table of Contents**

- [Getting Started](#getting-started)
- [Editing Marks Visually](#editing-marks-visually)
- [Adding a Mark](#adding-a-mark)
- [Removing a Mark](#removing-a-mark)
- [Defaults](#defaults)
- [Completing the Session](#completing-the-session)

# Getting Started
Editing data using this method is a manual way for you to inspect the scroll data and at the same time mark it up into different components.
This method can be used before and after [editing the data using scripts](vised), depending on what aspects of the data you are looking at.  Marks can help you visually interpret the data and will also save the marks selections on the data that you have made. This information can be used later to isolate or chop up the data into the different selections.
  
![visedmanscrollpolt](/uploads/ff8f04c1ba1c958c469ed2949350871c/visedmanscrollpolt.png)

In order to start directly editing and placing marks load the scroll data by going to:
* *Edit -> Visually Edit in Scroll Plot*   
![editvised](/uploads/6c63ca972df84b01f4ceee7d9438c038/editvised.png)  
  
The first pop up that shows up should look similar to the figure below.
![viseditscrollplot](/uploads/70d7e10bd23f9c06310c9a1d25e5ffd7/viseditscrollplot.png)  

If you haven't already go check out the [Configuration Page](config) to find out what each of these interface fields are. If you have already created or loaded a configuration file then most of these fields will already be complete.   
 *** 

The most important field for this manual editing method is the *key select command [keyselectcommand]* as it is where you can define each of your editing key strokes. You will be creating a cell array of strings that should follow this pattern:  
* **key_press,function_called('key_action1','key_value1'...'key_action2','key_value2'...)**  
* Each on a separate line    

First is the keyboard key that you going to assign a certain action to. Next a comma, followed by the function that you be calling with this key press, most commonly this is *ve_eegplot()* or  *ve_edit()*. These functions are explained on the [Function Page](functions) as well as in the built in Matlab help command.

![keyselectcommandpopup](/uploads/ba528b6b91025cc4209eea7654807716/keyselectcommandpopup.png)   

ve_eegplot and ve_edit function both contain different common actions you may want as hotkeys in them, some of which are outlined below. You can call as many key_action as you would like in the same function. You can also assign a key to call two different functions, by simply creating a new line and reusing the same designated key stroke.

### ve_eegplot

| **key_action** | **key_value**       | **Description**                                       |
|------------|-----------------|---------------------------------------------------|
| 'topoplot' |  `<figure handle>`      | Draws a topographic plot of the time selected  |
| 'drawp'         | `<movement direction>` | Refreshes and redraws the figure                            |

Where movement direction is
* 0 - to redraw
* 1 - to move left by one window
* 2 - to move left by one second
* 3 - to move right by one second
* 4 - to move right by one window

### ve_edit   

| **key_action** | **key_value**       | **Description**                                       |
|------------|-----------------|---------------------------------------------------|
| 'quick_event_make' or 'qem' | 'name_of_event' | Insert event at latency of mouse pointer |
| 'quick_channel_flag' or 'qcf' | 'name_of_chan_info_mark_label' | Flag the channel at mouse pointer with the named mark |
| 'select_mark' or 'sm' | 'on' or 'off' | Select (winrej highlight) the period of time flagged by time_info mark under the mouse pointer |
| 'add_winrej_marks' or 'awm'      | 'name_of_time_info_mark'   | Insert a mark on the data selected by the winrej highlight under the mouse pointer|
| 'remove_winrej_mark' or 'rwm' | 'name_of_time_info_mark' | Remove the named time_info mark on for the period of winrej highlight under the mouse pointer. If the 'name_of_time_info_mark' is set as 'pop_select' a pop up selection appears on each use.|
| 'add_page_mark' or 'apm' | 'name_of_time_info_mark' | Applies a mark to the whole page window           |
| 'remove_page_mark' or 'rpm'        | 'name_of_time_info_mark' | Removes a mark from the whole page window         |
| 'page_forward' or 'pf'            | 'on' or 'off'                                  | Moves 1 page forward, based on the time displayed |
| 'data_move' or 'dm'          | 'on' or 'off'                              | Data move from data2 to data array for selected period|

Once you have input all of the keystrokes that you want to be editing with you should make sure that the other configuration settings are set as you like them as well. Across the top of the pop up page there are four additional selections that were not in the configuration interface.
![toppartofvisuallyedit](/uploads/f5f5a4cb468f3b94ae6f1ca2ce8ed9bf/toppartofvisuallyedit.png)

***  

You can change these fields by typing or by clicking the `| ... |` button and using the selection tool.  
**1.** Channels to display in the window. In this field you can select what channels you would like to display in the pop up scroll data window. Alternatively you can also use the *number of channels to display* option  in the main config fields and use the side scroll bar to navigate the window.  
**2.** Events to display. This will filter which events will be displayed on the scroll data.  
**3.** Marks types to include in rejection. This section contains the marks types that you will be rejecting when you click the *Update EEG Structure button*. By default this field contains *manual* marks.  
**4.** At the top right there is a drop down selection between EEG and ICA data types. The marking system works the same way in ICA components mode, where instead of displaying the scroll data it will display the components data.

# Editing Marks Visually  
When you click the `| Ok |`button at the bottom of the interface it should bring you a scroll plot of your data that is set up the way you specified in the configuration. If you get an error in the matlab command window, make sure you have  [set up you default renderer](https://git.sharcnet.ca/bucanl_eeglab_extensions/vised_marks/wikis/home#set-up-figure-renderer) correctly.

Marks can either be in the time (y - axis) or in the channels (x - axis) depending on what functions you are using. 
* If you are selecting a channel (shift + left click) you will see the whole channel get selected. In the case of a removal this will remove the whole channel from the data. 
* If you are selecting using the winrej tool (left click -> drag -> left click)  in the time axis you will be selecting a particular time but also be selecting all of the channels at once. In the case of doing a removal you will be deleting all of the channel data during that time frame, the missing time will then be indicated by a boundary event. You can not remove the a time section from only one channel, as the time of all the channels need to match. 
**Please Note, the vertical location of the color indicator on the screen does not matter**, as it is applied to all of the channels during the selected time frame. If you have two colors during the same time frame it means the data is flagged for both reasons. If you scroll up and down through the channels you will see that the color marks do not move while the channels scroll up and down unattached. 

# Adding a Mark
To start adding marks use the winrej tool **and** hover your mouse over the selected data and try using one of the hotkeys you have assigned.
In the example below a ***awm*** mark named ***custom_mark*** was added by using the *key select command* string:

```matlab
m,ve_edit('awm','custom_mark')
```
 Using an addition mark for the first time will cause this pop up to appear.

![newmarkinfo](/uploads/269ba078587b070793123ce01dca1b75/newmarkinfo.png)

It should already be populated with most of the information you provided. Make sure you select a color for the mark to by typing in the [R G B] or by clicking the `|      |` button and selecting from a color pallet. Once you have finished with this pop up you should see the mark appear on top of the data.

![markworked](/uploads/a29d9850c6469a5c54e339b07af3b5fe/markworked.png)
In this example the navy blue *custom_mark* (see the name on the right side of the window) that we created above, was added to the area where the winrej had highlighted from approximately 84 to 87 seconds.

# Removing a Mark
The process to remove a mark is very similar. Start by using the winrej tool to select the area where you would like to remove a mark. Make sure to keep your mouse hovered over that selection when pressing your designated remove key. In the example below part of the navy blue mark called *custom_mark* will be removed with the  ***rwm*** command specified to remove ***custom_mark*** by using the string:

```matlab
M,ve_edit('rwm','custom_mark')
```
or 

```matlab
M,ve_edit('rwm','pop_select')
```
No pop ups will appear in the first case as the marks to be removed was specified to remove *custom_mark*. In the second case a pop up will appear as you will be able to select any off the existing marks, making it a more versatile but less efficient hotkey command.
![removeworked](/uploads/0bec655c6120884a52da115a2fc132c9/removeworked.png)

# Defaults
If you leave the function ve_edit() blank then on your keystroke will give you this popup to create an action.
![newremovepopup](/uploads/5cd95b0b25d6cea9453645a2b3d26125/newremovepopup.png)
From this interface you can either make an **event** or  a **toggle a channel** command. 
   
**Event**   
* Make sure the  *Edit events:* button is selected.    
* Under *Event type:* put the event name.    
* Click `| Ok |`.   
  * You should see a new event line created where your mouse was positioned.  

**Channel**  
* Make sure the *Toggle channel marks status* button is selected
* Select the mark designation, *manual* type is the default, but you can also make this the same as other channel marks.  
* Select the channel you wish to apply this to.  
* Click `| Ok |`.
 * You should see the channel you selected is now highlighted with the designated marks color.   


# Completing the Session
Once you have marked the data as you would like you will need to click the `| Update EEG Structure |` button at the bottom right of the window. What this does is it will take the marks that you have added and convert them to the structure EEG.marks, this will essentially save your changes so that next time the data is loaded you will see your marks.  
Additionally and even more importantly clicking the `| Update EEG Structure |` button will delete any data that you have marked for rejection. These marks were specified in the *Marks types to include in rejection* part of the config file and by default contains all marks under the *manual* name. This method is great for manually removing messy or unwanted sections from the data. 

***

*Updated/Verified by Brad Kennedy on 2017-08-16*

*Updated/Verified by Mike Cichonski on 2019-02-26*

[ :arrow_up: Top of Page](#)  
[ :house: Home](home)
