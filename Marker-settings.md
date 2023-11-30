
![image](https://github.com/g4ixt/QtTinySA/assets/76836635/e1f7c864-3ae3-40f9-8cb2-c2217061a1f5)

The markers are vertical dotted lines, set to the same colour as their associated trace (see 'trace settings').  
When the scan is running, they show their set frequency and the associated signal level in dBm.  This label can be dragged vertically.  

Marker 1 is the reference but the other three can be set to 'delta', i.e. to a fixed frequency offset from Marker 1.  The offset 'delta' is set by clicking on a marker and dragging it.  When some delta markers are set, Marker 1 switches to a solid line when it is dragged to a different frequency.

Markers dragged outside the sweep frequency range top showing the signal level.  'Delta' markers will stop at the start or stop frequency if Marker 1 is dragged too far, but the offset is maintained when Marker 1 is moved back.  

The markers can also be set to 'peak', in which case they will seek the _peak associated with the marker's trace_ - the first four highest signals will be used.  The peak markers will not track signals below the 'M Pk Threshold' setting.

The small '<' button next to M1 will move all enabled markers to the sweep start frequency.  The '^' button sets them spaced through the sweep range.  Markers remain on their set frequency when disabled, so (referring to the screenshot) if M2 only is needed at the start frequency it would be necessary to turn off the others before pressing the '<' button and turn it on again afterwards.