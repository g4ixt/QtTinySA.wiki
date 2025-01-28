![Markers](https://github.com/user-attachments/assets/d5d623ec-1368-4650-aab6-47e9b8d82b7f)
  
The markers are vertical yellow lines labelled with their number and an arrow pointing upwards.  When the scan is running, they show their set frequency in MHz at the top left of the screen and the associated signal level in dBm.  Markers dragged outside the sweep frequency range stop showing the signal level.
  
All markers can have an associated 'delta marker' toggled on/off by clicking the marker line.  Dragging the delta marker with the mouse at any time sets its frequency offset from the main marker. The delta marker is a dotted line with a 'delta' symbol, its related marker number and the relative or absolute frequency and level.  Clicking the delta marker switches between absolute and relative.
  
![delta_marker](https://github.com/user-attachments/assets/dd589ea5-6ed6-433f-ba0a-72ab667c8545)
  
The markers can be set to Off, Normal, Max or Min. Max and Min will track the peak/min associated with the marker's trace processed data and up to 9 levels can be set to track (e.g. the highest, 5th highest and 9th highest peak).
  
The peak markers will not track signals below the 'Peak Marker Detection Threshold' line value, set in the 'preferences' screen or outside of the vertical frequency boundary lines.  All these lines are light blue, dotted and have a directional arrow label.  Dragging the lines changes the value but does not update the default threshold level set in 'preferences'.
  
The small '<' button will move all enabled markers to the sweep start frequency.  The '^' button sets them spaced through the sweep range.  Markers remain on their set frequency when disabled.
  
The check-box 'show fixed frequency markers,' next to the 'Run' button, enables the fixed frequency markers (set in 'preferences') and the check-box below it, 'Show/Hide fixed marker Labels,' turns the label on or off or rotates it to be vertical.