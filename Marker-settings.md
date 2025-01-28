![Markers](https://github.com/user-attachments/assets/d5d623ec-1368-4650-aab6-47e9b8d82b7f)
  
The markers are vertical yellow lines labelled with their number and an arrow pointing upwards.  When the scan is running, they show their set frequency in MHz at the top left of the screen and the associated signal level in dBm.
  
All markers can have an associated 'delta marker' enabled.  This is toggled on/off by clicking the marker line.  Dragging the delta marker with the mouse sets its frequency offset from the main marker. The delta marker label shows a 'delta' symbol and the frequency offset.  When delta markers are set

Markers dragged outside the sweep frequency range stop showing the signal level.
  
The markers can also be set to 'peak', in which case they will seek the peak associated with the marker's trace - the first four highest signals will be used.  The peak markers will not track signals below the 'Peak Marker Detection Threshold' setting in the 'preferences' screen.  From v0.10.0, when peak markers are selected the detection threshold level is shown by a labelled dotted red horizontal line, which can be dragged up and down to change the threshold.  Dragging this line does not update the threshold level in 'preferences'.
  
The small '<' button next to M1 will move all enabled markers to the sweep start frequency.  The '^' button sets them spaced through the sweep range.  Markers remain on their set frequency when disabled, so (referring to the screenshot) if M2 only is needed at the start frequency it would be necessary to turn off the others before pressing the '<' button and turn it on again afterwards.
  
From v0.10.0 the check-box 'Presets' enables the fixed frequency markers (set in 'preferences') and the check-box 'Labels' turns the label on or off.