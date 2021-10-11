# Parallel Ports
## 1.7 – Parallel Port Triggers:
This section serves to give the user some idea where to find the parallel port implementation within SST task within the PsychoPy Builder UI.


### Builder implementation:
The builder Components used for each parallel port trigger are located under the following Routines:
  - `  1` 'countdown' -> "block_port"
  - `  2` 'standby' -> "focus_port" 
  - `  4` 'go_stim' -> "gostim_port"
  - ` 16` 'go_feedback' -> "go_press_port"
  - ` 32` 'go_feedback' -> "go_fb_port" 
  - `  4` 'stop_stim' -> "stopstim_port"
  - `  8` 'stop_stim' -> "sound_port"
  - ` 16` 'stop_feedback' -> "stop_press_port"
  - ` 32` 'stop_feedback' -> "stop_fb_port" 
  - ` 64` 'ITI' -> "ITI_port"
  - `128` 'End' -> "end_port" 

Under each Parallel Port Component you will find a list of available addresses under __Port Address__ located within the Hardware tab. 

### Changing the Port Address you are using:
As stated above, if you want to change which parallel port a Component outputs to you can find the list of avalible addresses under __Port Address__ located within the Hardware tab. However, if your address isn't located there you will need to add it to PsychoPy's list of addresses under system preferences (yes, it is this unnecessarily complicated). To add your address to the list go to __File__ -> __preferences__, see Figure 2. Then, once your in `Psychopy Preferences` go to the __Hardware__ tab and add your address to the list of__parraell ports__. Click `Apply`, save the experiment, and then (becuase the ports don't update immediately) close and reopen it.

![](https://raw.githubusercontent.com/Neil-McNaughton-Lab/EEG-StopSignalTask/main/doc/figures/change_parrallel_port.png)
<p align="center" style="font-size:10px">
    Figure 2<br />  
    Menus you will need to navigate in order to add a new parrallel port to 
    PsychoPy's list of available ports.
</p>

